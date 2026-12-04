# Honor model names and folder prefixes in explicit manifest FQN selectors

I reused the manifest matcher for explicit fqn selections and graph roots. The tests check model names, folders, full paths, downstream selection, and exclusions with a source in the same folder.

Upstream: https://github.com/astronomer/astronomer-cosmos

Regression coverage: [tests/dbt/test_selector.py](tests/dbt/test_selector.py)
Base revision: 492c225a688d6d4d73eefdb102a00c47ed8338e6
