## 0.1.11 (2026-12-16)

### Build

- **deps**: Bump the docker-compose group in /config with 4 updates

## 0.1.10 (2026-11-29)

### Bug Fixes

- **compose**: Restart the frontend until the backend resolves

### Build

- **deps**: Bump postgres from 18 to 19 in /config
- **deps**: Bump commitizen from 4.19.4 to 4.20.1 in the pip group
- **deps**: Bump the docker-compose group in /config with 5 updates
- **deps**: Bump https://github.com/igorshubovych/markdownlint-cli
- **deps**: Bump https://github.com/commitizen-tools/commitizen
- **deps**: Bump https://github.com/astral-sh/ruff-pre-commit

## 0.1.9 (2026-11-23)

### Features

- **cli**: Add down --force to wipe a stack without logging in

### Bug Fixes

- **settings**: Meet the Penpot 2.19 password policy
- **compose**: Disable the admin console Penpot 2.19 turns on by default

### Build

- **deps**: Bump the docker-compose group in /config with 4 updates
- **deps**: Bump commitizen from 4.19.3 to 4.19.4 in the pip group
- **deps**: Bump https://github.com/astral-sh/ruff-pre-commit
- **deps**: Bump https://github.com/commitizen-tools/commitizen

## 0.1.8 (2026-11-16)

### Build

- **deps**: Bump the docker-compose group in /config with 4 updates
- **deps**: Bump wyld-cz from 0.4.1 to 0.5.0 in the pip group
- **deps**: Bump https://github.com/astral-sh/ruff-pre-commit
- **deps**: Bump wyld-cz from 0.4.1 to 0.5.0 in the pre-commit group

## 0.1.7 (2026-11-13)

### Build

- **deps**: Bump the docker-compose group in /config with 4 updates

## 0.1.6 (2026-11-04)

### Build

- **deps**: Bump the pip group across 1 directory with 2 updates
- **deps**: Bump https://github.com/astral-sh/ruff-pre-commit
- **deps**: Bump https://github.com/igorshubovych/markdownlint-cli
- **deps**: Bump https://github.com/commitizen-tools/commitizen
- **deps**: Bump the docker-compose group in /config with 4 updates
- **deps**: Bump the github-actions group with 2 updates

## 0.1.5 (2026-10-13)

### Bug Fixes

- **templates**: Export downloads through the CLI endpoint

## 0.1.4 (2026-10-13)

### Bug Fixes

- **settings**: Each local stack opens on its own localhost name

## 0.1.3 (2026-10-13)

### Bug Fixes

- **compose**: Postgres 18 data sits on a tmpfs it accepts

### Build

- **deps**: Bump the docker-compose group in /config with 4 updates
- **deps**: Bump the pip group with 2 updates
- **deps**: Bump wyld-cz from 0.3.1 to 0.4.1 in the pre-commit group
- **deps**: Bump https://github.com/commitizen-tools/commitizen
- **deps**: Bump https://github.com/astral-sh/ruff-pre-commit

## 0.1.2 (2026-10-07)

### Bug Fixes

- **compose**: Penpot images carry literal tags Dependabot can bump

### Build

- **deps**: Bump https://github.com/astral-sh/ruff-pre-commit
- **deps**: Bump postgres from 15 to 18 in /config

## 0.1.1 (2026-09-25)

### Bug Fixes

- **templates**: export keeps only what the live file holds

### Build

- **deps**: Bump https://github.com/commitizen-tools/commitizen
- **deps**: Bump wyld-cz from 0.3.0 to 0.3.1 in the pre-commit group
- **deps**: Bump commitizen from 4.18.1 to 4.19.0 in the pip group
- **deps**: Bump valkey/valkey from 8.1 to 9.1 in /config
- **deps**: dependabot covers every pinned ecosystem
- **ci**: publish to pypi on tag push

## 0.1.0 (2026-09-20)

### Features

- **tests**: suite for templates, settings and the confirms
- **stack**: disposable penpot stack as an installable package

### Build

- **ci**: github actions and dependabot
- **lint**: pre-commit, commitizen and markdownlint configuration
- **make**: developer entry points and dependencies

### Documentation

- **docs**: readme for users and contributing for the rest
