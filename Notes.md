# Notes

## CCPv2

### Version management

#### Requires manual work

* `/.bine.json`<br>
  Run `go tool bine list --outdated` or `go tool bine upgrade` directly.

* `/.dagger/main.go`<br>

* `/buf.gen.yaml`<br>

* `/buf.yaml`<br>
   Manual updates, then run `buf dep update` to update the lock file.

* `/.pre-commit-config.yaml`<br>
   uvx pre-commit autoupdate

* `/worker/pyproject.toml`

#### Automated with Dependabot

* `/go.mod`<br>
* `/.github/workflows/*`<br>
* `/web/package.json`<br>
* `/Dockerfile`<br>

#### Deps that need special care

#### protovalidate