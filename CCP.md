Welcome to the CCP wiki!

Reminders:
- [ ] Write an integration test to validate the start of transfer by dropping contents to a watched directory workflow
- [ ] Figure out TODOs around auto-approval, e.g. see PreconfiguredChoice (Transfers.Decide)
- [ ] Identify more issues around the path list parameter in PackageCreate

List of minor tasks that don't have a GitHub issue:
- [ ] Speed up integration tests by reusing MySQL instances between runs.
- [ ] Idiomatic type and field names in sqlc-generated code using overrides (see [issue #7](https://github.com/artefactual-labs/ccp/issues/7)).

### Ideas

- [ ] Support in-browser transfer uploads<br>
      Connect must have some way to support this, e.g. see [link](https://www.emcfarlane.com/blog/2023-05-16-grpc-large-files)).
- [ ] Deprecate transfer types
- [ ] Deprecate outputClientScriptJob (two chain links!)
- [ ] Reimplement search using Bleve and task routing
- [ ] Embed MCPClient
- [ ] Support installations without SS
- [ ] Make the copy of the transfer part of the workflow