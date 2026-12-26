# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) preset for [NicoVIII](https://github.com/NicoVIII)'s repositories: weekly update pull requests, 7 days after a release at the earliest, with minor and patch updates grouped. Submodules are updated monthly.

## Using it

1. Give the [Renovate app](https://github.com/apps/renovate) access to the repository.
2. Add a `renovate.json`:

   ```json
   {
     "$schema": "https://docs.renovatebot.com/renovate-schema.json",
     "extends": ["github>NicoVIII/renovate-config"]
   }
   ```

3. In `.devcontainer/devcontainer.json`, put a comment directly above every tool version:

   ```jsonc
   // renovate: datasource=github-releases depName=casey/just
   "version": "1.59.0"
   ```

   The official `node`, `go`, `python` and `ruby` features and the base image need none.
4. If there is a devcontainer, let Dependabot update its features, with a `.github/dependabot.yml` that lists only the `devcontainers` ecosystem. The preset leaves features out because Renovate [cannot refresh `devcontainer-lock.json`](https://github.com/renovatebot/renovate/discussions/43169).
5. Leave Dependabot security updates on. The preset turns Renovate's own off.

**A lockfile refresh does not wait 7 days.** Check the release dates of the packages it changed before merging it.

The rules and their reasons are in [`default.json`](default.json).

## Changing it

See [`CONTRIBUTING.md`](CONTRIBUTING.md).
