### Tasks without issues

##### P0

- [ ] Write an integration test to validate the start of transfer by dropping contents to a watched directory workflow.
- [ ] Figure out TODOs around auto-approval, e.g. see PreconfiguredChoice (Transfers.Decide).
- [ ] Identify more issues around the path list parameter in PackageCreate, are we formatting the paths properly for Storage Service?

##### P1

- [ ] Context linter is reporting a few small issues
- [ ] Speed up integration tests by reusing MySQL instances between runs.
- [ ] jobDecider expects implements to call `l.j.markComplete`, can we not do that ourselves from the parent exec?

##### P2

- [ ] Idiomatic type and field names in sqlc-generated code using overrides (see [issue #7](https://github.com/artefactual-labs/ccp/issues/7)).
- [ ] The `store` implements a lot of types that overlap with our proto types, should I have `store` use the latter instead? E.g. see how a Job is defined in both places.


### Integration with vanilla Archivematica

- Update Compose config to execute CCP instead of MCPServer.
- Update Dashboard to talk to the Admin API instead of using the RPC-API.
- Update ansible-archivematica-src, am-packbuild and deploy-pub.

### Ideas

Ignore this, it's just a bunch of random thoughts coming up while doing other work.

- Support in-browser transfer uploads.<br>
  Connect must have some way to support this, e.g. see [link](https://www.emcfarlane.com/blog/2023-05-16-grpc-large-files)).
- Deprecate transfer types.<br>
  This is a desire in vanilla Archivematica.
- Deprecate watched directories.<br>
  Used when switching chain context, but not really necessary.<br>
  Used when starting new transfers, but can be safely deprecated given the better workflows provided.<br>
- Deprecate outputClientScriptJob.<br>
  If we can afford making it a global config parameter, or per-request.<br>
  Only used for AIP and DIP store, it'd be a nice simplification.
- Deprecate decisions.<br>
  I don't think this is really possible but hey.
- Reimplement search using Bleve and task routing.<br>
  We could ditch Elasticsearch entirely!
- Embed MCPClient.<br>
  Is this really hard? See https://github.com/kluctl/go-embed-python.
- Support installations without Storage Service.<br>
  Someone may prefer not to use Storage Service, we've seen that before.
  There are only a few interactions throughtout the entire process.
- Make the copy of the transfer part of the workflow.<br>
  There is too much work going on outside the workflow.
- Rewrite controller using an event-based system similar to Temporal.<br>
  That would allow for greater visibility and resilience.