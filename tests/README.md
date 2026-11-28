# tests/

How to re-run the scripts under `tests/`, what each one prints, and which scripts not to run.

This file is a contributor aid, not ratified spec content ([AGENTS.md:63](../AGENTS.md)). It follows C-1 ([AGENTS.md:53](../AGENTS.md)): each `[FACT]` names where to check it, and `[REC]` is advisory. Line numbers refer to commit `0eaaba6`.

## Requirements

- [FACT] Each command below was run from the root of a fresh clone, once each with Python 3.11.18, 3.12.3 and 3.13.18 as `python3`, and gave the output shown here.
- [FACT] The six scripts in §1, §2 and §4 import only the standard library and the local `r1_normalizer` and `r1_compressor` modules in `tests/phase2/` ([r1_compressor.py:88](phase2/r1_compressor.py#L88), [derive_b_prime_double.py:18-19](phase2/r1_ab/derive_b_prime_double.py#L18-L19)). None of them makes a network or model call. `_stats.py` also runs `git` ([_stats.py:37-41](v0.2/scoring/_stats.py#L37-L41)).

## 1. Self-tests: 22 checks

| Command | Expected output | Exit code |
|---|---|---|
| `python3 tests/phase2/r1_normalizer.py` | Six `[PASS] …` lines, then `6/6 self-tests PASS` | 0 |
| `python3 tests/phase2/r1_compressor.py` | The Test B, B′ and B″ blocks, then `Round-trip B' -> B : PASS` and `Round-trip B'' -> B: PASS` | 0 |
| `python3 tests/v0.2/strip_test_b_markers.py --selftest` | `strip_test_b_markers.py v0.2-strip-1.0: 14/14 PASS` | 0 |

- [FACT] On a failure each script prints the failing case and exits with 1 ([r1_normalizer.py:167](phase2/r1_normalizer.py#L167), [r1_compressor.py:121](phase2/r1_compressor.py#L121), [strip_test_b_markers.py:258-259](v0.2/strip_test_b_markers.py#L258-L259)).

## 2. Regeneration checks

| Command | Expected output | Exit code |
|---|---|---|
| `python3 tests/v0.2/scoring/_unseal.py` | On stderr: `EpistemicLogician_scores.tsv: 60 rows -> EpistemicLogician_scores_unsealed.tsv`, then the same line for `IndependentRater_scores.tsv` | 0 |
| `python3 tests/phase2/r1_ab/derive_b_prime_double.py` | `[OK] mab1: B' and B'' derived; round-trip PASS`, the same for `mab2` to `mab5`, then `ALL PASS` | 0 |

- [FACT] Both scripts overwrite tracked files: `_unseal.py` the two `*_unsealed.tsv` files in `tests/v0.2/scoring/` ([_unseal.py:24-27](v0.2/scoring/_unseal.py#L24-L27)), `derive_b_prime_double.py` the ten files in `tests/phase2/r1_ab/test_b_prime/` and `test_b_doubleprime/` ([derive_b_prime_double.py:3-5](phase2/r1_ab/derive_b_prime_double.py#L3-L5)). At `0eaaba6` the rewritten files are byte-identical to the committed ones.
- [FACT] `derive_b_prime_double.py` prints `FAILURES PRESENT` and exits with 1 if a round-trip fails ([:97-98](phase2/r1_ab/derive_b_prime_double.py#L97-L98)). `_unseal.py` stops with an error if a `blind_id` is missing from the seal ([:69-72](v0.2/scoring/_unseal.py#L69-L72)).

## 3. Clean-tree check

After §1 and §2, this prints nothing:

```sh
git status --porcelain --untracked-files=all
```

- [FACT] The imports at [r1_compressor.py:88](phase2/r1_compressor.py#L88) and [derive_b_prime_double.py:18-19](phase2/r1_ab/derive_b_prime_double.py#L18-L19) write `tests/phase2/__pycache__/`. The root [`.gitignore`](../.gitignore) ignores it.
- [REC] Treat any line printed here as a regression.

## 4. `_stats.py`: one output differs from its committed text

```sh
python3 tests/v0.2/scoring/_stats.py
```

[FACT] Expected output, exit code 0 (`<clone>` is the absolute path of the clone):

```text
wrote <clone>/tests/v0.2/scoring/_kappa.md (36 lines)
wrote <clone>/tests/v0.2/scoring/_test_b_delta.md (36 lines)
wrote <clone>/tests/v0.2/scoring/_ratification.md (33 lines)
## Phase 5 stats — corpus pinned at `0d67287`

Logician rows (raw): 60
IR rows (raw): 60
After ERR drop (7433b2505a5181bf, qid V02-D-SCI-003 cond=B): Logician=59, IR=59
Joined on blind_id: 59

VERDICT: FAIL
```

- [FACT] `VERDICT` is the verdict the script computes from the scores and writes to `_ratification.md`. It is not a test result: the script exits with 0 whatever the verdict ([_stats.py:464-465](v0.2/scoring/_stats.py#L464-L465)).
- [FACT] `_kappa.md` and `_test_b_delta.md` come out byte-identical. `_ratification.md` does not. Its committed verdict reads "INCONCLUSIVE (with strict-reading FAIL noted as alternate)" ([_ratification.md:27](v0.2/scoring/_ratification.md)), while the regenerated one reads "FAIL". `git status --porcelain` then shows ` M tests/v0.2/scoring/_ratification.md`.
- [FACT] The committed file leaves it to a RedTeam audit and CEO ratification to pin which reading is canonical ([_ratification.md:31](v0.2/scoring/_ratification.md)).
- [REC] Do not commit the regenerated file. Restore it with `git checkout -- tests/v0.2/scoring/_ratification.md`.
- [FACT] The script reads its inputs with `git show origin/main:<path>` ([_stats.py:37-41](v0.2/scoring/_stats.py#L37-L41)), so it needs `git` and a clone with an `origin/main` ref.

## 5. Scripts not to run

- [FACT] Nine scripts hard-code a Windows `WORKSPACE` path: [`_blind_cells.py:20`](v0.2/_blind_cells.py#L20), [`_build_closeout_readme.py:8`](v0.2/_build_closeout_readme.py#L8), [`_build_snapshots.py:9`](v0.2/_build_snapshots.py#L9), [`_build_user_messages.py:13`](v0.2/_build_user_messages.py#L13), [`_run_ablation.py:15`](v0.2/_run_ablation.py#L15), [`_run_main_cells.py:18`](v0.2/_run_main_cells.py#L18), [`_score_ablation.py:20`](v0.2/_score_ablation.py#L20), [`_snapshot_gen_end.py:9`](v0.2/_snapshot_gen_end.py#L9) and [`_strip_and_lint.py:23`](v0.2/_strip_and_lint.py#L23). `grep -n '^WORKSPACE' tests/v0.2/_*.py` lists them.
- [FACT] Two of them start a local `claude` CLI (`claude -p`), which means live model calls. `CLAUDE_CMD` is set at [`_run_main_cells.py:23`](v0.2/_run_main_cells.py#L23) and [`_run_ablation.py:21`](v0.2/_run_ablation.py#L21), and run with `subprocess.run` at [`_run_main_cells.py:87-88`](v0.2/_run_main_cells.py#L87-L88) and [`_run_ablation.py:73-74`](v0.2/_run_ablation.py#L73-L74).
- [FACT] Two of them read files under `~/.claude`: `CLAUDE.md`, `settings.json` and the `*.md` files of a project memory directory ([`_build_snapshots.py:67`](v0.2/_build_snapshots.py#L67), [`:103-104`](v0.2/_build_snapshots.py#L103-L104), [`:144`](v0.2/_build_snapshots.py#L144), [`:171`](v0.2/_build_snapshots.py#L171); [`_snapshot_gen_end.py:32`](v0.2/_snapshot_gen_end.py#L32), [`:48-49`](v0.2/_snapshot_gen_end.py#L48-L49), [`:82`](v0.2/_snapshot_gen_end.py#L82), [`:116-117`](v0.2/_snapshot_gen_end.py#L116-L117)). `_build_snapshots.py` copies the content of `~/.claude/settings.json` verbatim into `_hooks_snapshot.md` ([:120-123](v0.2/_build_snapshots.py#L120-L123), [:141](v0.2/_build_snapshots.py#L141)), and the content of the memory files into `_automemory_snapshot.md` ([:178-184](v0.2/_build_snapshots.py#L178-L184), [:207](v0.2/_build_snapshots.py#L207)).
- [FACT] Three of them do not parse on Python 3.11, which reports "f-string expression part cannot include a backslash": [`_build_user_messages.py:102`](v0.2/_build_user_messages.py#L102), [`_score_ablation.py:141`](v0.2/_score_ablation.py#L141) and [`_snapshot_gen_end.py:44`](v0.2/_snapshot_gen_end.py#L44). They parse on 3.12 and 3.13, which allow this syntax ([PEP 701](https://peps.python.org/pep-0701/)).
- [REC] Keep these nine scripts out of CI and agent runs.
- [FACT] There are 15 `.py` files under `tests/`. §1, §2 and §4 cover six of them, and this section covers the other nine.
