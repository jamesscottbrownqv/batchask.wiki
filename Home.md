Welcome to the batchask wiki!
# batchask Wiki

## Installation

Requirements: a recent runtime for the project's stack. Everything else
is handled by the lockfile / requirements list.

```bash
git clone <repo-url> && cd batchask
# install deps per README, then run the smoke test
```

## Upgrading

Pull latest, reinstall deps if the lockfile changed, run tests once.
Breaking changes are called out in release notes.

## Troubleshooting

- **permission errors** → check file ownership in the data dir
- **weird output** → locale issue, set `LC_ALL=C.UTF-8`
- **slow first run** → cold cache, subsequent runs are fast

## Links

- Issue tracker for bugs
- Releases page for changelogs
