# koala-planner

Koala solves Fully Observable Non-Deterministic (FOND) Hierarchical Task Network (HTN) planning problems in the
formalism of Chen and Bercher [1]. Inputs are written in an extended HDDL [4] where the `oneof` keyword marks
non-deterministic effects; grounding is done by an unchanged build of PANDA's parser and grounder [3]; search is AO*
with several heuristics [2]. The repository is a four-stage pipeline glued together by Python: parse HDDL (C++),
ground (C++, PANDA grounder), serialize to JSON (Python), then search (Rust) (`CLAUDE.md`, "What this is"). The Rust
core also exposes a typed library API (`planner/src/lib.rs`), a generated noun-verb CLI (`ggen.toml` describes it as
an "Ontology-authoritative noun-verb interface over the Koala FOND-HTN planner core"), a pure-Rust grounded
serializer, and a `wasm32-wasip1` adapter. This fork (`seanchatmangpt/koala-planner`) tracks a staged migration of the
frontend toward Rust while keeping the original pipeline as a differential oracle (`docs/DIFFERENTIAL_ORACLE.md`,
`docs/UPSTREAM_SUBMISSION.md`).

## Layout

- `parser/` - C++ HDDL parser, a `pandaPIparser` fork (`parser/README.md`); `CLAUDE.md` "Repo layout" describes the
  fork as unmodified. Builds the `pandaPIparser` binary.
- `grounder/` - C++ PANDA grounder. `grounder/src/` is tracked in-tree; `grounder/pandaPIgrounder` is a gitlink
  (submodule commit `2dcc487`), and `grounder/build.sh` clones and builds upstream with two local patches
  (`grounder/0001-boruvka-endian.patch`, `grounder/0002-makefile.patch`).
- `serializer/` - Python: `htn_parser.py` (grounded `result.sas+` to planner JSON), `htn_serializer.py`,
  `fond_merger.py`, `prob_preprocessor.py` (detects and strips probabilistic annotations before parsing).
- `planner/` - Rust crate `planner` (`planner/Cargo.toml`): the `planner` binary, the library in `planner/src/lib.rs`,
  and the feature-gated `koala` agent CLI under `planner/src/bin/koala/`.
- `crates/koala-serializer/` - pure-Rust serializer from the PANDA grounded format to Koala grounded JSON
  (`crates/koala-serializer/src/lib.rs`); the Python serializer remains its differential oracle.
- `crates/koala-wasm/` - `cdylib` adapter exporting `koala_alloc`, `koala_call`, `koala_dealloc`; takes grounded JSON,
  does no parsing or filesystem access (`crates/koala-wasm/src/lib.rs`).
- `ontology/koala-planner.ttl`, `queries/`, `templates/`, `gates/`, `ggen.toml` - RDF source for the generated
  noun-verb CLI wrappers (`planner/src/bin/koala/plan.rs`, `problem.rs`, `oracle.rs` are marked GENERATED).
- `solve.py`, `batch_solve.py` - end-to-end orchestration for one problem or a `domains/<name>/` directory.
- `docs/` - `DIFFERENTIAL_ORACLE.md`, `UPSTREAM_SUBMISSION.md`, and per-version notes under `docs/jira/`.

Note: `.gitignore` excludes `*.hddl`, `*.txt`, and most `*.json`, so no example domains are tracked. Example grounded
problems live in `planner/test_domains/*.json` and `planner/src/domain_description/htn_domain/test_case.json`.

## Build

The parser and grounder are the upstream PANDA tools; follow their build requirements.

- Parser: from `parser/`, run `make`. The `all` target in `parser/makefile` produces `pandaPIparser` and needs
  `bison`, `flex`, and `gengetopt` (the makefile defaults to `/opt/homebrew/opt/{bison,flex}/bin` on Darwin).
- Grounder: from `grounder/`, run `./build.sh`. The script clones `panda-planner-dev/pandaPIgrounder`, initialises its
  `cpddl` submodule, applies `0002-makefile.patch`, and runs `make` in `cpddl/` and `src/`
  (`grounder/build.sh`). Upstream notes that `zip` and `gengetopt` are required (`grounder/README.md`).
- Planner: from `planner/`, build with `cargo build --release`. This produces `target/release/planner`, which
  `solve.py` looks for (it falls back to `target/debug/planner`). The repository has no `Makefile.toml`, so
  `cargo make` is not a recipe here.

Optional surfaces:

- Agent CLI: from `planner/`, build with `cargo build --release --features agent-cli` to get the `koala` binary
  (`[[bin]] name = "koala", required-features = ["agent-cli"]` in `planner/Cargo.toml`).
- WASM adapter: `scripts/koala_wasm_build.sh` builds `crates/koala-wasm` for `wasm32-wasip1` and prints the artifact
  path `crates/koala-wasm/target/wasm32-wasip1/release/koala_wasm.wasm`.

## Usage

Full pipeline, from the repository root (`solve.py` resolves `parser/`, `grounder/`, `serializer/`, and `planner/`
relative to the current directory):

```
$ python solve.py /path/to/domain.hddl /path/to/problem.hddl [mode] [heuristic] [--tiebreak policy-size|closure|combined] [--mem-limit GB] [--output path] [--keep-json]
```

- `mode` is one of `--fixed`, `--flexible`, `--andstar-fond`, `--fixed-ld`; the binary defaults to `--flexible`.
- `heuristic` is one of `--ff`, `--add`, `--max`, `--lmcut`. `solve.py` defaults to `--ff` when none is given.
- Domains with probabilistic annotations are detected by `serializer/prob_preprocessor.py` and preprocessed
  automatically; `solve.py` deletes each stage's intermediates as it goes and removes `planner/result.json` after
  search unless `--keep-json` is passed.

The planner binary takes serialized JSON, not raw HDDL:

```
$ cd planner
$ cargo run --release -- <problem.json> [--fixed|--flexible|--andstar-fond|--fixed-ld] --ff|--add|--max|--lmcut [--tiebreak ...]
```

A heuristic flag is required; without one the binary prints a usage error and exits with code 2. Unknown arguments and
duplicate mode or heuristic flags are rejected the same way rather than silently ignored (`CliConfig::from_args` in
`planner/src/main.rs`). `--tiebreak` applies to `--andstar-fond` only.

Agent CLI (requires the `agent-cli` feature), with commands generated from `ontology/koala-planner.ttl`:

```
$ koala plan solve <grounded.json> [mode] [heuristic] [tiebreaker]
$ koala problem serialize <grounded_input> <output_json> [probability_map]
$ koala oracle compare <legacy.json> <candidate.json>
```

The oracle compares two grounded JSON artifacts for semantic equality, ignoring object key order but preserving array
order (`docs/DIFFERENTIAL_ORACLE.md`). All three verbs are declared `kp:selectOnly true` in `ontology/koala-planner.ttl`
and enforced by `gates/verb-contract.rq`: they consume grounded artifacts only and never parse HDDL or ground;
`plan solve` computes a policy, `oracle compare` a report, and `problem serialize` writes Koala grounded JSON
(`planner/src/bin/koala/handlers.rs`).

Batch runs over `domains/<name>/` directories use `batch_solve.py <name>...`, which solves each problem with
`--fixed` under `--add`, `--max`, and `--ff` (`batch_solve.py`).

## Search modes and architecture

`planner/src/main.rs` selects one of four search loops over the same `FONDProblem`; they intentionally do not share one
generic search (`CLAUDE.md`, "Planner architecture"):

- `--fixed` (`planner/src/search/fixed_method/`): A* over a fixed decomposition method, goal check `is_goal_strong_od`.
- `--fixed-ld`: the same A* loop with goal check `is_goal_strong_ld`
  (`planner/src/search/fixed_method/goal_checks.rs`).
- `--flexible` (default, `search_graph/`): AO* over the full HTN+FOND space including method choice.
- `--andstar-fond` (`planner/src/search/htn_andstar/`): min-cost search with an explicit reach graph and the
  `policy-size`, `closure`, and `combined` tiebreakers (`planner/src/search/htn_andstar/partial_policy.rs`).

Shared layers: `domain_description/` (grounded JSON to `FONDProblem`), `task_network/`, `relaxation/` (bridges
classical heuristics onto the non-deterministic domain), `heuristics/` (`h_add`, `h_max`, `h_ff`, `h_lmcut`),
`graph_lib/`, and `search/acyclic_plan/` (policy representation).

## Tests

Tests are colocated `#[test]` modules and sibling `test_cases/` directories rather than a top-level `tests/` folder,
for example `planner/src/search/fixed_method/test_cases/` and `planner/src/search/htn_andstar/domain_tests.rs`.

```
$ cargo test --manifest-path planner/Cargo.toml
$ cargo test --manifest-path planner/Cargo.toml --features agent-cli
$ cargo test --manifest-path crates/koala-serializer/Cargo.toml
$ cargo test --manifest-path crates/koala-wasm/Cargo.toml
```

These are the steps run by `.github/workflows/rust-qualification.yml` ("Rust qualification"), which also builds the
WASM artifact. The workflow triggers on `pull_request` and on pushes to branches other than `main`.

## References

[1] Chen and Bercher, *Flexible FOND HTN Planning: A Complexity Analysis* (2022),
<https://bercher.net/publications/2022/Chen2022FlexibleFONDHTNs.pdf>
[2] *Laying the Foundations for Solving FOND HTN problems: Grounding, Search, Heuristics (and Benchmark Problems)*.
The former README linked this entry to a bare `#`; no URL for it is recorded in the tree.
[3] *On Succinct Groundings of HTN Planning Problems*, <https://ojs.aaai.org/index.php/AAAI/article/view/6529>
[4] Holler et al., *HDDL: An Extension to PDDL for Expressing Hierarchical Planning Problems*,
<https://staff.fnwi.uva.nl/g.behnke/papers/Hoeller2020HDDL.pdf>

## Repository status

| Field | Value | Evidence |
| --- | --- | --- |
| As-of commit | `be5b53a` | `git -C /Users/sac/koala-planner rev-parse HEAD` -> `be5b53af012056ae05cf1141ba65cc163967be52` |
| Branch | `main` | `git -C /Users/sac/koala-planner branch --show-current` |
| Primary language | C++ (`.cpp`, 15805 lines), all under `parser/src` and `grounder/src` | `git ls-files '*.cpp' \| xargs wc -l` |
| First-party language | Rust (`.rs`, 11674 lines: `planner/` 10696, `crates/` 978) | `git ls-files '*.rs' \| xargs wc -l` |
| Active source lines | 33777 (`.rs .py .cpp .h .hpp .c .toml .ttl .yml .sh`) | `git ls-files '*.rs' '*.py' '*.cpp' '*.h' '*.hpp' '*.c' '*.toml' '*.ttl' '*.yml' '*.sh' \| xargs wc -l` |
| Tracked files | 231 | `git -C /Users/sac/koala-planner ls-tree -r --name-only HEAD \| wc -l` |
| Last commit | 2026-12-05, `chore: preserve in-flight work (sweep 2026-12-05)` | `git -C /Users/sac/koala-planner log -1 --format='%cI %s'` |
| Status | active | Last commit is 3 days before the 2026-12-08 sweep date; 224 commits on `main` (`git log --format=%h \| wc -l`) |

Not a vendored checkout as a whole: `parser/` and `grounder/` are PANDA forks, but the Rust core, serializer, WASM
adapter, ontology, and docs are first-party additions. The `readme.md` at HEAD was last changed in commit `bada547`
(2026-11-16), before the 2026-12-05 commit.
