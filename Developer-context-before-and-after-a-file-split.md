# Developer context before and after a file split

*Measured 2026-12-21 from KensaiApp's own run logs. Every figure was read, none estimated. The run
logs stay on the machine that ran them, so the figures cannot be re-read from this repository; the
method and the commands are below.*

## The question

Does splitting a big source file make KensaiApp's developer agent start its work with less context?

## The answer in short

**The measured runs do not show it.**

1. **The first turn does not move.** Every developer run measured here starts at 35,000 to 36,800
   tokens of context, before and after every split. That figure is the prompt, the skill and the
   hooks. The run has not opened a file yet, so a split cannot change it.
2. **The developer does not load a big file whole.** On the 3,400-line commit builder it read 250 to
   700 lines it needed, in slices. Each run that read a slice spent 8,700 to 15,600 tokens of context on it (one 12-line read cost 3,679), and that
   stayed in that range as the file shrank to 1,289 lines.
3. **The one whole-file read is the clean example.** The developer read the 1,342-line security
   bookkeeping tool whole, in two reads, for 24,187 tokens. In the same change, the next run read the
   file after it had shrunk to 658 lines. It read 360 lines, for 6,406 tokens.
4. **The context where the developer starts acting did not fall.** That figure is measured at its
   first edit, and it is 138,000 to 236,000 tokens on both sides of every split. Over all developer
   runs, the weekly median of this figure rose from about 150,000 in October and November to 210,000
   to 227,000 in December.
5. **A large measured drop in start-up context exists, but it is not a code split.** It came when the
   developer was given only its task's slice of the plan, and stopped reading the language packets
   whole. That cut the context at its first act from 155,533 to 111,688–126,465 tokens, and in a
   second change from 238,276 to 102,299. The figures are in an existing report (§ 5).

## How the figures were read

- **Population.** Developer runs are `development-implementation` launches. A chain log in the dev
  instance's `system/logs/` names each one, with its run id, change key, model and run log. The launch
  parser is `core/tools/kensai/domain/run_sizes/launches.py`, the same one the run-size recorder uses.
- **Spend.** The telemetry gateway (`core/tools/telemetry_gateway.py`) reads the run log through the
  installed ka-telemetry package: `read_usage`, then `spend_by_model`. Five classes are kept apart:
  input, output, cache read, cache write 1h and cache write 5m. "Total" is their plain sum. The
  existing readers never add them up, and the total is given here for
  completeness.
- **Context of a turn** = `input_tokens + cache_read_input_tokens + cache_creation_input_tokens` of
  one assistant response. The classes are the package's own (`ka_telemetry/context_gauge.py`,
  `_CONTEXT_CLASSES`), and the response is counted once per message id. **First turn** is the first
  response. **At first edit** is the response that makes the first `Edit`/`Write`. **Peak** is the
  largest.
- **What a read cost** = the context of the next response minus the context of the response that
  made the read. Two reads in one step share one figure. The figure also carries that response's own
  output, so a tiny read shows a few thousand tokens.
- **Cross-check.** For run `12505093`, the gateway's figures equal the run-size record the recorder
  wrote at the time: peak 226,255, cache read 4,152,006 and cache write 222,855. That record is in
  KensaiApp's `system/logs/run-sizes/`.
- **The recorded run-size records lack spend for most December runs.** 238 of 348 December developer
  records carry `gap: "telemetry package not installed"`. So every spend figure below was read fresh
  from the run log, and none was taken from a record. The command is in § Reproduce.

All runs below are Claude `claude-sonnet-5-5`, which is the model the chain log names and the one the
usage carries. Times are UTC.

## 1. Security bookkeeping tool — whole-file read, before and during its split

`core/tools/security_bookkeeping.py`, KensaiApp's own repository. It had 1,342 lines on `main` before merge
`0a412faad` (the first parent `841912f95`). The developer split it inside that one change,
`2026-12-09_normalise-reads-a-cargo-audit`, and the file shrank commit by commit: 1,341 lines at
`2258b9e8a` (task 2), 658 at `1d3a29d2b` (task 11, 17:53:00), 413 at `7ca3958f8` (task 12, 17:56:08)
and 45 at `94a867d55` (task 14).

| | Before: run `17f87177` | After (mid-split): run `6f76e3ad` |
|---|---|---|
| Run log | `claude-development-implementation-20261209-174244-98140.jsonl` | `…-20261209-175406-48107.jsonl` |
| Started | 2026-12-09 17:42:44 | 2026-12-09 17:54:06 |
| File length when read | 1,342 lines (the read returned lines 1–1343) | 658 at the first read (17:55:18), 413 at the second (17:56:11) |
| Reads of the file | lines 1–700 and 700–1343: **the whole file** | lines 1–360, then 94–414, then 1–40 |
| Context those reads added | 12,666 + 11,521 = **24,187** | 6,406 + 5,152 + 1,700 = 13,258 (**6,406** for the first read) |
| First turn | 35,083 | 35,104 |
| At first edit (log line) | 201,694 (126) | no edit (the run committed through scripts) |
| Peak | 261,751 | 267,997 |
| Responses | 62 | 72 |
| Input / output | 126 / 1,309 | 148 / 1,449 |
| Cache read / cache write 1h / 5m | 11,659,234 / 253,209 / 0 | 13,117,901 / 259,455 / 0 |
| Total, five classes | 11,913,878 | 13,378,953 |

**How comparable.** This is the strongest pair. It is the same change, the same model and the same
file, in back-to-back runs. But the second run is a resumed run with different tasks: tasks 12 to 14,
after the first run landed 2 to 11. Its whole-run totals are not a before/after of the split. Only the
per-read figures are: 24,187 tokens for the file whole at 1,342 lines, against 6,406 for the slice of
the 658-line file the next run read first.

An earlier run read the file whole too. Run `7c094a1b` (2026-11-10, change
`2026-11-10_the-security-skill-runs-the-clis`, log `…-20261110-165520-34078.jsonl`) read lines 1–600
and 594–1193, for 11,193 + 10,619 = 21,812 tokens. No developer run touched the new modules after
the split. The `run-sizes` records show nothing under `kensai/*/security_bookkeeping.py`,
`cargo_audit_reading`, `osv_scan_reading` or `bookkeeping_jobs` after 2026-12-09. So no "after" run
exists on the split code itself.

## 2. Commit builder — a 3,400-line file shrunk change by change

`core/tools/commit_builder.py`, KensaiApp's own repository. Its length on `main` at each change's start
(`git rev-list -1 --first-parent --before=<start> main`): 3,436 on 2026-12-10, then 3,402, 3,018,
2,739, 2,450, 1,966, 1,444, 1,289 and 865 through 2026-12-17/18, and gone at `fa076def6`. The table
gives every developer run of these changes that the chain log names. The 2026-12-17 changes are all
"X moves to domain" refactors in one seed, so they are alike in kind but not in size.

| Change (key, shortened) | Lines on `main` | Run | First turn | At first edit | Peak | Total, five classes | Read of the file (lines) | Context those reads added |
|---|---|---|---|---|---|---|---|---|
| 12-10 put-back-texts-hold | 3,436 | `8983d489` | 35,369 | 235,710 | 257,847 | 4,730,434 | none | — |
| | | `47c373ba` | 35,403 | 228,958 | 249,544 | 5,019,552 | 99–110 | 3,679 |
| 12-17 message-formats-move | 3,402 | `06d6e82e` | 36,528 | 236,070 | 288,577 | 16,941,830 | 1–330, 660–769, 1050–1299 (690) | 15,579 |
| 12-17 provenance-resolvers-move | 3,018 | `ff381e71` | 36,506 | 142,518 | 268,401 | 14,304,406 | none | — |
| 12-17 directional-check-moves | 2,739 | `4ad75d8f` | 36,482 | 161,819 | 267,193 | 8,351,432 | 100–549 (450) | 9,488 |
| | | `12afb01a` | 36,503 | 148,471 | 256,469 | 11,185,778 | 155–554 (400) | 8,754 |
| 12-17 version-markers-move | 2,450 | `785ab945` | 36,461 | 151,599 | 268,918 | 11,232,942 | none | — |
| | | `3b33d036` | 36,482 | 164,064 | 263,465 | 15,851,921 | four slices (246) | 11,516 |
| | | `d9124054` | 36,762 | 148,171 | 282,141 | 13,411,716 | 640–879, 1–200, 196–375 (620) | 13,708 |
| 12-17 branch-marker-guard-moves | 1,966 | `5427add8` | 36,513 | no edit | 271,303 | 10,281,097 | none | — |
| | | `dc8a7d51` | 36,534 | 153,520 | 267,369 | 12,740,886 | none | — |
| | | `57b8c3db` | 36,814 | no edit | 252,851 | 10,616,370 | 625–884, 884–913 (290) | 9,143 |
| 12-17 changelog-contract-moves | 1,444 | `ecda8831` | 35,990 | 201,104 | 275,608 | 8,860,135 | none | — |
| | | `c8ae028c` | 36,522 | 138,704 | 265,978 | 12,878,359 | none | — |
| 12-17 commit-merge-advance-to-git-port | 1,289 | `e8eab528` | 36,731 | 151,233 | 273,891 | 10,410,791 | 100–659 (560) | 11,358 |
| | | `335c4f74` | 36,506 | no edit | 266,892 | 13,853,343 | none | — |
| | | `10ecc18b` | 36,540 | 152,726 | 155,299 | 3,092,902 | none | — |
| | | `26f71f3d` | 36,570 | no edit | 207,160 | 6,405,243 | none | — |
| 12-18 command-moves-to-entrypoints | 865 | `62e3078c` | 36,499 | 162,217 | 262,676 | 12,469,132 | none | — |
| | | `dded4680` | 36,520 | no edit | 287,036 | 17,382,153 | none | — |
| | | `cffd84d9` | 36,800 | no edit | 273,127 | 17,194,780 | none | — |

Run logs are `claude-development-implementation-<stamp>.jsonl`, where the stamp is the run's start:
`20261210-135454-38637`, `20261210-140054-86423`, `20261217-010628-11783`, `20261217-071049-51556`,
`20261217-092939-76780`, `20261217-093635-34819`, `20261217-140131-86254`, `20261217-141243-44585`,
`20261217-143135-97318`, `20261217-175815-10388`, `20261217-180726-39326`, `20261217-182403-37040`,
`20261217-200053-2629`, `20261217-201035-56777`, `20261217-222734-70787`, `20261217-223611-57663`,
`20261217-225458-48127`, `20261217-232028-66768`, `20261218-010354-87230`, `20261218-012101-32849`
and `20261218-014054-96956`, in the table's order.

**What it shows.** The file shrank from 3,402 to 1,289 lines. The developer's reading of it stayed at
8,700 to 15,600 tokens a run, in slices it chose. The first turn stayed at about 36,500. The context
at first edit stayed in 138,704 to 236,070, and the peaks stayed at the 250,000 pause cap. No figure
here falls with the file's length.

**How comparable.** The model, the walk and the kind of task are the same, but every change moves a
different part, so the tasks differ in size. Many runs reached the file through `grep` and `sed` in
the shell rather than `Read`. Those calls are not in the "read" columns. These figures cannot show
the split's effect, and the post should not present them as if they did.

Not in the table: run log `…-20261217-231342-11073.jsonl`. Its watcher log says no chain log names it,
so it has no change key from the launch record. It read 592 lines of the file in four slices, for
14,026 tokens.

## 3. ka-telemetry `_stream_read.py` — no developer run

`ka_telemetry/_stream_read.py` went from 3,178 to 3,076 lines at `076555b` and to 3,037 at `dfea865`
(both 2026-12-11, in the ka-telemetry dev clone). No developer run in any instance's `run-sizes`
records touched it. The only run that did is a code-integrity run on Codex (`2c1785be`, 2026-12-11,
in another KensaiApp instance), which is not the developer. There is nothing to measure here.

## 4. Across all developer runs, by week

Every Claude developer run log in KensaiApp's `system/logs/`. The figures are medians.

| ISO week | Runs | First turn | At first edit (runs with an edit) | Peak |
|---|---|---|---|---|
| 2026-W40 | 77 | 32,466 | 151,169 (43) | 255,041 |
| 2026-W41 | 58 | 30,154 | 140,305 (23) | 168,719 |
| 2026-W42 | 39 | 30,709 | 186,685 (21) | 200,344 |
| 2026-W43 | 53 | 30,575 | 159,651 (20) | 248,889 |
| 2026-W44 | 69 | 31,160 | 161,510 (44) | 240,553 |
| 2026-W45 | 41 | 31,620 | 133,708 (22) | 201,389 |
| 2026-W46 | 64 | 32,062 | 152,757 (41) | 232,722 |
| 2026-W47 | 80 | 32,683 | 157,054 (51) | 210,040 |
| 2026-W48 | 170 | 33,645 | 226,566 (74) | 282,554 |
| 2026-W49 | 87 | 33,986 | 219,804 (30) | 269,581 |
| 2026-W50 | 121 | 35,221 | 222,013 (53) | 264,944 |
| 2026-W51 | 143 | 36,449 | 210,160 (68) | 268,675 |

The first turn grew slowly as the prompt and skill grew, from about 30,000 to about 36,500. The
context at first edit rose in late November, and the splits in W50 and W51 did not bring it down.
Much else changed in those weeks too: test-first reviews, language packets and task slices. So this
table can refute a broad drop, but it cannot attribute a change to anything.

## 5. The drop that is measured — documents handed in slices

An earlier internal KensaiApp report, "The slices are proven on a real walk" (2026-12-17). It measures **first act**: the first turn after the run is given its first task's
slice. That is a better start-up figure than first edit, but it takes a reading of each log.

| Change, run | What the run read at start-up | First turn | First act |
|---|---|---|---|
| product-development, `065707` | made the review, read the language packets whole | 36,486 | 155,533 |
| product-development, `070729` · `072726` · `075134` | took the saved review result | 36,753 · 36,541 · 36,309 | 113,328 · 126,465 · 111,688 |
| ka-reader, `002640` | was given the whole plan | 28,420 | 238,276 |
| ka-reader, `010518` | read no language packet whole | 28,475 | 102,299 |

This is a document split, the plan and the packets handed in pieces, and not a code-file split. The
report states its own limits: the runs within a change differ in the tasks they were given.

## Reproduce

Run from KensaiApp's `core/tools/` with a Python that has the ka-telemetry package installed. `$DEV` is the instance's root. These are read-only. Each script reads the chain logs and the run
logs, and writes nothing.

Spend, first turn, first edit and peak for a run, by run id prefix or run-log name. This is what
filled the tables:

```python
import sys, json, re
from pathlib import Path
import telemetry_gateway as g
from kensai.domain.run_sizes.launches import launches
inst = Path(sys.argv[1]); ids = sys.argv[2:]
t = g.build_telemetry()
CLS = ("input_tokens", "cache_read_input_tokens", "cache_creation_input_tokens")
where = {}
for log in sorted((inst / "system" / "logs").glob("*.log")):
    text = log.read_text(errors="replace")
    if "Telemetry:" in text:
        for l in launches(text):
            if l.run_id: where[l.run_id] = l
for rid in ids:
    l = next(v for k, v in where.items() if k.startswith(rid))
    p = Path(l.log_path)
    spend = t.spend_by_model(t.read_usage(p, t.files))     # five classes per model
    seen, ctx, first_edit = set(), [], None
    for line in p.open(errors="replace"):
        d = json.loads(line)
        if d.get("type") != "assistant": continue
        m = d["message"]; u = m.get("usage") or {}
        if u and m["id"] not in seen:
            seen.add(m["id"]); ctx.append(sum(u.get(c) or 0 for c in CLS))
        if first_edit is None and any(b.get("type") == "tool_use" and b.get("name") in ("Edit", "Write", "MultiEdit")
                                      for b in m.get("content") or [] if isinstance(b, dict)):
            first_edit = ctx[-1]
    print(rid, l.key, l.model, ctx[0], first_edit, max(ctx), spend)
```

Invoked as `python summary.py $DEV 17f87177 6f76e3ad`.

What a read cost: for each `Read` of a path, the context of the response that made it, and the
context of the next response. Each `Read` result's first and last line numbers give the lines read.

File lengths: `git -C $DEV show <sha>:<path> | wc -l` at the SHAs named above.
