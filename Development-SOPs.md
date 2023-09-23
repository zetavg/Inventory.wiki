# Adding a new package

1. Add the package under `./packages/`, or under `./` if it's a main package (e.g. application).
2. Modify `./.github/workflows/ci.yml` so that the new package will be tested with the CI workflow.
3. Modify `./scripts/yarn-install-all.sh`.
