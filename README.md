# Install the Session Manager plugin for the AWS CLI

[![tests](https://github.com/ankurk91/install-session-manager-plugin-action/actions/workflows/tests.yaml/badge.svg)](https://github.com/ankurk91/install-session-manager-plugin-action/actions)
[![lint](https://github.com/ankurk91/install-session-manager-plugin-action/actions/workflows/lint.yaml/badge.svg)](https://github.com/ankurk91/install-session-manager-plugin-action/actions)

GitHub Action to install the Session Manager plugin for the AWS CLI.

### Features

* Caches the downloaded installer, keyed on the version
* Installs the latest release, or a version you pick
* Works on GitHub Actions and [Gitea Actions](https://docs.gitea.com/usage/actions/)
* Works on Ubuntu and Amazon Linux 2023 runners (`x86_64` and `arm64`)

### Usage

```yaml
on:
  push:
    branches:
      - main

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Install the Session Manager plugin
        uses: ankurk91/install-session-manager-plugin-action@v1
        with:
          cache: true # optional, defaults to true
          version: latest # optional, defaults to latest

      - name: Start session
        run: aws ssm start-session --target instance-id
```

### Input options

| Name      | Required | Default  | Description                                                  |
|-----------|----------|----------|--------------------------------------------------------------|
| `cache`   | No       | `true`   | Cache the downloaded installer                               |
| `version` | No       | `latest` | Version to install, for example `1.2.835.0`, or `latest`     |

On `latest`, the action looks up the current version on every run and puts it in
the cache key, so a new release is not hidden by an old cache entry. Set
`version` to keep your pipeline on a fixed build.

### Requirements

> [!IMPORTANT]
> This action expects the AWS CLI to be already installed on your runner.

> [!NOTE]
> This action runs Bash scripts and needs `curl` on the runner.

### References

* https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html

### License

This repository is licensed under the MIT [License](LICENSE.txt).
