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

* `buf.build/go/protovalidate` is listed by `go.mod`,
* `buf.build/gen/go/bufbuild/protovalidate/protocolbuffers/go` is listed by `go.mod`
* `buf.build/bufbuild/protovalidate` is listed by `buf.yaml` and `buf.lock`

Make sure they're all compatible with each other. The [protovalidate-go releases page](https://github.com/bufbuild/protovalidate-go/releases) often describes compatibility details. Then run the command below, make sures that the tests are still passing and commit the changes:

    just gen-buf

For an example, see this pull request: https://github.com/artefactual-labs/ccp/pull/82/commits.