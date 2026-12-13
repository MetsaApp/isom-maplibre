# isom-maplibre: agent instructions

## Validation

`.github/workflows/ci.yml` checks every pull request on a free GitHub-hosted runner (the repo is public): go vet, go test, `go generate` with no change under `src/`, then `npm ci`, `npm run build` and `npm test`. Its `ci-ok` job is the required check on main; wait for it with `pr-wait <pr> -R MetsaApp/isom-maplibre`. The release workflow runs the same steps before it publishes.

