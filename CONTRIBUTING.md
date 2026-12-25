# Contributing

A change on `main` reaches every repository that extends the preset at its next Renovate run, and an invalid preset stops Renovate in all of them. Validate it first:

```sh
npx --package renovate -- renovate-config-validator --strict --no-global default.json
```

To see which updates a change leads to, run Renovate locally in a repository that extends the preset. `--dry-run=lookup` writes nothing. Point a config file at the branch under test:

```sh
echo '{"extends": ["github>NicoVIII/renovate-config#my-branch"]}' > /tmp/renovate-test.json
RENOVATE_CONFIG_FILE=/tmp/renovate-test.json GITHUB_COM_TOKEN=$(gh auth token) LOG_LEVEL=debug \
  npx renovate --platform=local --dry-run=lookup
```
