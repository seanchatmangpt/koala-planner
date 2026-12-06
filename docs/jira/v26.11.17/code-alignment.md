# code-alignment — koala-planner v26.11.17

Standing: PASS

## Identity
- Path: `/Users/sac/koala-planner`
- Branch at generation: main
- HEAD: bada54783c45dfe3e27fecd2500f4fb39d143032
- Tracked files: 230
- Tracked docs markdown: 3

## Build manifests (tracked at the commit above)
- `ggen.toml`
- `CLAUDE.md`

## Top-level layout (tracked file counts)
- `.`: 6
- `.github`: 1
- `crates`: 5
- `docs`: 3
- `gates`: 1
- `grounder`: 56
- `ontology`: 1
- `parser`: 64
- `planner`: 86
- `queries`: 1
- `scripts`: 1
- `serializer`: 4
- `templates`: 1

## Prior doc waves
- `docs/jira/v26.11.16`

## Falsifiers
- Any tracked path above absent at HEAD, or a count differing from `git ls-files`.
- HEAD sha not equal to or an ancestor of the live HEAD.

## Acceptance
```bash
python3 ~/zcode-cli/scripts/docs_v261117.py validate /Users/sac/koala-planner
```
Expected: exit 0 and `PASS`.

## See Also
- `~/zcode-cli/scripts/docs_v261117.py`
