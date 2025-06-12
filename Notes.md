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

#### Deps that need special care

##### protovalidate

See this pull request: https://github.com/artefactual-labs/ccp/pull/82/commits. `buf.build/go/protovalidate` is listed in your `go.mod`, but also in `buf.yaml`. There is also `buf.build/gen/go/bufbuild/protovalidate/protocolbuffers/go` in your `go.mod`. Make sure they're all compatible with each other. The [protovalidate-go releases page](https://github.com/bufbuild/protovalidate-go/releases) often describes compatibility details.