# Notes

## CCPv2

### Versions

* `/.bine.json`<br>
  Run `go tool bine list --outdated` or `go tool bine upgrade` directly.
* `/go.mod`<br>
* `/.dagger/main.go`<br>
* `/.github/workflows/*`<br>
* `/web/package.json`<br>
* `/buf.gen.yaml`<br>
* `/buf.yaml`<br>
   Manual updates, then run `buf dep update` to update the lock file.
* `/.pre-commit-config.yaml`
   uvx pre-commit autoupdate
* `/worker/pyproject.toml`
* `/Dockerfile`<br>