# RunWindowReceipt

[配布ZIPをダウンロード](./RunWindowReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**One shared run-end encoded array. Many overlapping consumers.**

A free offline planner for restoring selected logical subranges of Apache Arrow Run-End Encoded (REE) views from an old data contract while protecting other candidate views sharing the same underlying array. It checks clipped physical slices, detects incompatible overlapping requirements, and proposes a minimum record-difference repair subject to locked endpoints and a physical run budget. The repaired array can be written to a new Arrow IPC stream and verified with real PyArrow.

## Why

REE stores cumulative run ends and one value per physical run. A sliced Arrow REE array has a logical offset and length; its underlying children may still describe the original array. Treating the raw child records as a standalone window silently shifts or extends the window. IPC serialization may normalize that offset.

More importantly, restoring one view's old range can change another view of the same candidate base. A local repair per view cannot guarantee that both constraints hold together.

Example 01: old base ends [2,5,10], values ["ok","late","ok"]; candidate base ends [3,7,10], values ["ok",null,"ok"]. The main view starts at old offset 1 / candidate offset 2 and restores logical [0,4). A second tail view is protected. The planner retains the locked end 7, inserts only (6,"late"), and preserves all three original candidate records. Example 02 asks for two different old values at the same candidate positions; example 03 asks to restore and simultaneously protect incompatible values; both block with source windows and interval evidence. Example 04 shows compatible overlaps.

## Existing functionality and difference

- [Arrow Columnar format, run-end encoding](https://arrow.apache.org/docs/format/Columnar.html#run-end-encoded-layout) specifies the outer logical length, run-end children and null value runs.
- [PyArrow 25.0.1 RunEndEncodedArray API](https://arrow.apache.org/docs/25.0/python/generated/pyarrow.RunEndEncodedArray.html) exposes the logical offset, physical offsets/lengths, raw children and slice.
- The [Arrow IPC writer](https://github.com/apache/arrow/blob/main/cpp/src/arrow/ipc/writer.cc) normalizes REE slices for serialization. [Arrow .NET Normalize](https://arrow.apache.org/dotnet/current/api/Apache.Arrow.RunEndEncodedArray.html) also explicitly offers a standalone normalized view. These are existing solutions to extracting one slice. This project does not claim slice normalization is new: it adds a shared-base multi-window restoration/protection contract, conflict witness, locked endpoints, and exact bounded run-record cost under a budget.
- Earlier portfolio [ListViewSpanReceipt](https://github.com/Masanori-Spec/list-view-span-receipt) restores ListView logical lists while preserving candidate child-prefix values and can append a shortest compatible suffix. REE uses cumulative positional run ends and one value per run, not ListView's per-row offsets and sizes. This project modifies only a synthesized REE base contract. It does not append a child suffix, audit ListView, or modify existing Arrow files.

The comparison is scoped to these documented capabilities, not a claim of patent novelty, market demand or comprehensive competing-product coverage.

## Start

Extract the ZIP, enter RunWindowReceipt:

    python run_window.py examples/01-offset-split/contract.json
    python run_window.py examples/01-offset-split/contract.json --native-check
    python run_window.py examples/01-offset-split/contract.json --export-ipc my-repair.arrow
    python run_window.py examples/01-offset-split/repaired-contract.json --native-check

Python 3.10+ standard library is enough for planning and all pure tests. Optional native verification/export needs installed PyArrow 25.0.1 (pinned to tested version). Both operations are offline. The export creates a new file only; an existing path is refused. The bundled .arrow files are synthetic Arrow IPC streams, not raw Feather or Parquet. For example:

    import pyarrow as pa
    with pa.ipc.open_stream("my-repair.arrow") as reader:
        a = reader.read_next_batch().column(0)
        a.validate(full=True)
        print(a.run_ends.to_pylist(), a.values.to_pylist())
        print(a.slice(2,4).to_pylist())

Avoid decoding an entire large logical array. The native verifier never does that for views longer than 512 elements. It checks normalized IPC children and decodes first/last positions of every physical clipped run. The output for a 10^12-logical-element compressed fixture stays small; this does not imply a downstream application can afford full decoding.

## Contract

Copy a contract.json. Exact fields:

- value_type: int64 or utf8. Actual null is supported; strings are valid Unicode text up to 128 characters, integers signed 64-bit, booleans and floats refused.
- old, candidate: {"run_end_type":"int16","run_ends":[3,7,10],"values":["ok",null,"ok"]} for utf8. Ends are strictly increasing positive cumulative exclusive ends, at most 512 physical records. Types int16/int32/int64, each must hold its endpoints; logical length capped at 10^12 for int64. Empty arrays use two empty lists. Redundant adjacent equal-valued records are legal and retained if cost permits. Candidate width stays unchanged.
- windows: up to 32 objects, each {"id":"main","old_offset":1,"candidate_offset":2,"length":7,"restore":[[0,4]]}. ID is unique ASCII alphanumeric, dash or underscore, 1–64 chars. Offsets are zero-based, lengths nonnegative and fully bounded by each base. Up to 64 sorted, disjoint, nonempty half-open restore intervals [start,end) in each window's **local coordinate system**. Adjacent intervals are allowed. All remaining positions in that window protect candidate values. Empty windows are valid.
- locked_ends: distinct existing candidate ends whose numeric endpoints cannot be removed (their record value may change if required). This is not a guarantee of stable physical run indices.
- max_runs: 0 to 512; maximum repaired physical run count.

Each requested local position maps to absolute candidate offset plus that position. A selected restore position requires its old window value from old_offset plus that same position. Every unselected position in every window requires its candidate value. A position outside all windows keeps the candidate. No priority, averaging, or implicit override is applied to conflicting requirements. Offsets and length are not changed.

## Receipt and result

- windows show old/candidate/repaired physical offset and length, and clipped run ends relative to the view, retaining redundant runs.
- conflicts: first 32 inconsistent elemental intervals with two concrete incompatible requirements. counts.conflict_intervals/conflict_cells give totals; the consistent-interval counts are not a completed repair in a blocked result.
- mandatory_run_count: logical value transitions, final endpoint and locked ends. If budget is smaller, report mandatory_ends and block.
- repair.array: complete new candidate base in original run_end_type; unchanged membership outside permitted targets. Copy this into candidate for an idempotent recheck.
- repair.removed_records and added_records are (end,value) records, and record_difference is their total. kept_records and optional_retained_ends explain the retention.
- status already_matches means no record difference; repairable means a different legal array (logical values may already match if budget forces consolidation); blocked is incompatibility or inadequate budget.
- exit code 0 for ready, 2 for blocked (no IPC file), 1 for invalid input, export refusal or unavailable native consumer. With --native-check or --export-ipc, the receipt includes actual physical bounds, IPC child arrays, count of logical positions checked, IPC byte length, and export status.

## Exact objective and limits

The planner sweeps old/candidate run intersections and local restore boundaries. Each elementary interval receives all active view requirements. A position can have only one value, so incompatible requirements are impossible under this model. On consistent intervals the desired logical value is fixed. Coalesce consecutive desired values to identify mandatory transition ends, then add the final endpoint and locked endpoints.

An output record is a pair (exclusive end, value). The symmetric difference from the original candidate record set is the cost; retaining the same pair counts as unchanged regardless of a changed run start. All mandatory endpoints must exist, and their values are fixed by the target. Every optional existing endpoint with matching value decreases cost by one when included (one extra output record and one extra retained pair, net -1). Any other optional endpoint increases cost. Thus select matching nonmandatory endpoints until the run budget is exhausted. Earliest endpoint breaks ties. This gives the exact minimum symmetric difference of records under the contract. It is not a byte-edit distance, minimum file size, stable run index or processing-speed guarantee.

The planner uses compressed runs/events, not a logical-length-size buffer. Bounds on run and window counts still limit the intermediate event list. It cannot repair conflicting aliases without changing the user's policy, change widths/offsets/lengths, import arbitrary IPC files, infer windows from application code, support floats/NaNs, nested Arrow types, multiple chunks, arbitrary schemas, or automatically update actual datasets. Use explicit synthetic/approved contract descriptions. No existing file is opened except the JSON contract; generated export is re-opened for verification.

## Verification

    python -B tests/oracle.py --pure
    python -B tests/oracle.py
    python -B tests/guards.py --pure
    python -B tests/guards.py
    python -B tests/fixtures.py --pure
    python -B tests/fixtures.py

Fixture generation creates new IPC files and will refuse to overwrite existing ones. For the native fixture rerun use a separate fresh copy of the source without the examples directory; keep your existing examples intact.

The independent small oracle expands at most eleven values, enumerates every possible partition, and compares exact record-set symmetric difference. The large oracle evaluates each compressed interval independently and uses a DP over endpoint choices and run budgets. The actual Arrow consumer compares slice physical bounds, serializes each view as an IPC stream, reopens it, validates the clipped children, and decodes full small views or first/last positions of all runs for large views. The CLI fixture suite additionally exports ready repaired bases as .arrow files and reopens them via independent reader code. Verification JSON reports are in verification/. Scope: synthetic data and PyArrow 25.0.1 on Linux; other runtimes/versions, real workloads, throughput and market demand not established.

MIT applies to authored files only; PyArrow is an external optional dependency and is not bundled.

Reference counts: 226 contracts across 488 windows, 22,744 exhaustive partitions, 498,482 independent DP states, 22 large/dense compressed cases with logical lengths up to 10^12; 61 repairable, 74 already matching, 60 overlap conflicts, 31 mandatory-budget blockers. Actual PyArrow: 1,811 IPC views, 28,728 physical runs, 56,494 decoded logical positions. CLI: 36 contracts, 24 repair rechecks/IPC file reopenings, 240 native CLI views, 39 invalid-contract guards and one native no-overwrite guard.
