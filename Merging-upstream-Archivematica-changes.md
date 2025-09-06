## Checking for upstream changes

Before merging new code from the Archivematica repository into our fork, it's useful to see what commits we don’t yet have. For this purpose, we provide the command:

    just worker-upstream-changes

This command:

* Ensures that a remote named `upstream` points to the official [Archivematica repository](https://github.com/artefactual/archivematica). If the remote does not exist, it is added automatically.
* Fetches the latest changes from upstream.
* Lists all commits that exist in `upstream/qa/1.x` but are not yet in the current branch (`HEAD`).

The output looks like this:

```
$ just worker-upstream-changes
d7d65b944 (tag: v1.18.0-rc.3, upstream/qa/1.x, upstream/HEAD) Upgrade dependencies
7c8954983 Migrate directives in CSP settings file
383f0ed85 Add dependabot.yml config file
e408e025a Update Docker images in dev services
445e901b8 Prevent UID/GID clashes more robustly in Docker builds
```

Each line represents one upstream commit that has not been merged into your local branch. This gives you a quick overview of what's pending before you start a merge.