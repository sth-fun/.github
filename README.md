# sth.fun Community Health Files

This repository provides organization-wide default issue templates and shared GitHub community health defaults for repositories under [sth-fun](https://github.com/sth-fun).

## Organization Profile

- [`profile/README.md`](profile/README.md) — Organization profile README displayed on [github.com/sth-fun](https://github.com/sth-fun)

## Shared Defaults

- [`.github/ISSUE_TEMPLATE/config.yml`](.github/ISSUE_TEMPLATE/config.yml) — Default issue chooser links to [sthfun.app](https://sthfun.app)
- [`.github/ISSUE_TEMPLATE/bug_report.yml`](.github/ISSUE_TEMPLATE/bug_report.yml) — Default Bug Report form
- [`.github/ISSUE_TEMPLATE/feature_request.yml`](.github/ISSUE_TEMPLATE/feature_request.yml) — Default Feature Request form

Repositories with their own `.github/ISSUE_TEMPLATE/` files (such as `AirLatch` and `SwiftPane`) automatically override these org defaults; all other repositories (including new projects and `*-Site` repos) inherit them automatically.
