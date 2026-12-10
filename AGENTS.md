# AGENTS.md

This repo is the source of the `rehanone.docker` Ansible **role** (repo root is the role root), not a playbook or collection. Namespace/name live in `meta/main.yml`.

## Commands

- Install required collection: `ansible-galaxy collection install -r collections/requirements.yml`
- Lint (the only CI check, config in `.config/`): `ansible-lint` — must pass.
- Syntax check: `ansible-playbook -i tests/inventory tests/test.yml --syntax-check`
- Functional test: `ansible-playbook -i tests/inventory tests/test.yml`

No Molecule/container harness exists. `tests/test.yml` installs the role on `localhost` as root (mutates the machine).

## Gotchas

- `tests/test.yml` references the role by name (`rehanone.docker`), so it runs whatever is installed in `~/.ansible/roles/rehanone.docker`, **not the working tree**. Point `ANSIBLE_ROLES_PATH` at a local symlink/install of this repo when testing edits.
- `ansible-lint` generates an untracked `.ansible/` dir containing a symlink to this repo; don't commit it.
- The main user-facing API is the nested `docker` mapping described in `README.md`. Most flat `docker_*` values in `defaults/main.yml` are internal; `vars/main.yml` assembles them into `docker_defaults`, which `tasks/docker.yml` recursively merges with the user's `docker` var (network entries also merged with `docker_network_defaults`). Add new options through that pipeline, not ad hoc.
- `docker_network_only` and `docker_apt_cache_valid_time` are exceptions: flat top-level vars consumed directly in tasks (not part of the `docker` mapping). `docker_network_only: true` skips packages, apt cache, upstream repo, and service management while still managing networks.
- OS-specific vars are chosen by `first_found` in `tasks/docker.yml`: `vars/{{ansible_facts.distribution}}.yml` -> `{{os_family}}.yml` -> `default.yml`. Add a `vars/<Distro|Family>.yml` file to support a new platform.
- Debian/Ubuntu use `docker-ce` packages and manage the upstream apt key/repo (`docker_upstream_manage: true` in their vars). Other platforms expect `docker` to already be available from configured package repos (`docker_upstream_manage: false`).
- The `Restart Docker` handler hardcodes service `docker`; keep that in mind if service name becomes configurable.

## Conventions

- Target the ansible-lint `production` profile; use FQCN module names.
- YAML files start with `# code: language=ansible` and `---`.
