# Maintaining Ansible Community execution environment images

This document covers the repository maintenance and test workflow for the execution
environments. For instructions on building and using the images, see the
[Using Community EE images](usage.md). For an overview of all Community EE image 
documentation, see the [documentation index](README.md).

## Prerequisites

Maintaining the EE images requires the following python packages in your local environment:

* uv
* ruff
* podman or docker
* ansible-navigator


## Generating locked Python dependencies

Each EE installs Python packages from its generated `requirements.txt`. Locking direct
and transitive versions improves supply chain security by making the exact dependency
set reviewable and traceable in Git.

The shared [generator](../../execution-environments/scripts/generate_python_requirements.py)
uses the `scripts` dependency group in the repository's root `uv` project. Run the
generator from the repository root after changing a collection, an explicit Python
requirement, or a constraint:

```bash
uv run --group scripts \
  execution-environments/scripts/generate_python_requirements.py \
  execution-environments/community-ee-base

uv run --group scripts \
  execution-environments/scripts/generate_python_requirements.py \
  execution-environments/community-ee-minimal
```

The files have separate ownership and purposes:

| File                          | Ownership           | Purpose                                                                                                                                            |
| ----------------------------- | ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `requirements.yml`            | Maintained manually | Declares Galaxy collections where needed (`community-ee-base` only). The generator installs them under `/tmp` and uses `ansible-builder introspect` to discover their Python dependencies. |
| `requirements-implicit.in`    | Generated           | Contains Python requirements discovered from collection metadata. Do not edit it.                                                                  |
| `requirements-explicit.in`    | Maintained manually | Adds packages that the EE must install independently of collection metadata.                                                                       |
| `requirements-constraints.in` | Maintained manually | Restricts package versions without adding packages.                                                                                                |
| `requirements.txt`            | Generated           | Contains the dependency lock resolved by `uv pip compile`. Do not edit it.                                                                         |

## Running the test suite

The repository's root [uv](https://docs.astral.sh/uv/) project provides a `test`
dependency group that builds each execution environment with
[`ansible-builder`](https://github.com/ansible/ansible-builder/) and verifies the
resulting image with [`pytest-container`](https://github.com/dcermak/pytest_container/)
and [`pytest-testinfra`](https://github.com/pytest-dev/pytest-testinfra).
The tests read the expected Fedora release, the pinned `ansible-core` and
`ansible-runner` versions (`requirements-explicit.in`), system packages
(`bindep.txt`), and Galaxy collections (`requirements.yml`, where present) from
each EE's definitions.

```bash
CONTAINER_RUNTIME=docker uv run --group test pytest -v
```

Run lint and formatting checks with [ruff](https://docs.astral.sh/ruff/):

```bash
uv run --group dev ruff format --check .
uv run --group dev ruff check .
```

A working `podman` or `docker` runtime is required. `pytest-container` defaults to
Podman when it is available. To explicitly use Docker instead, set
`CONTAINER_RUNTIME=docker` when running the tests. The first run builds the
images, pulls the Fedora base image, and installs collections, so it is slow.

To test one already-built image, select the matching EE and pass its local image
reference. For example, to reuse the tag produced by the test suite:

```bash
CONTAINER_RUNTIME=docker uv run --group test pytest -v \
  --ee-name community-ee-base \
  --image-ref localhost/community-ee-base:pytest
```

## Running the smoke tests

The [smoke test workflow](../../.github/workflows/execution-environments.yml)
builds and tests both execution environments. It runs for pull requests and pushes
to `main` that change the workflow file, the `execution-environments` directory, or
the root `pyproject.toml` or `uv.lock` files. It also runs every Monday at 08:00 UTC.

For each EE, the workflow:

1. Builds an image named `test-ee:<ee-name>` using the locked `build` dependency group.
2. Runs [`community-ee-base/tests.yml`](../../execution-environments/community-ee-base/tests.yml)
   for Base and [`community-ee-minimal/tests.yml`](../../execution-environments/community-ee-minimal/tests.yml)
   for Minimal with `ansible-navigator` from the locked `smoke-test` dependency group.

To run the same checks locally from the repository root, build and test each EE
from its directory:

```bash
cd execution-environments/community-ee-base
uv run --locked --only-group build \
  ansible-builder build -v 3 -t test-ee:community-ee-base
uv run --locked --only-group smoke-test \
  ansible-navigator -v --mode stdout --pull-policy never \
    --execution-environment-image test-ee:community-ee-base \
    run tests.yml

cd ../community-ee-minimal
uv run --locked --only-group build \
  ansible-builder build -v 3 -t test-ee:community-ee-minimal
uv run --locked --only-group smoke-test \
  ansible-navigator -v --mode stdout --pull-policy never \
    --execution-environment-image test-ee:community-ee-minimal \
    run tests.yml
```

## Related documentation

- [Usage: building and using the images](usage.md)
- [Release process](release-process.md)
- [Release announcements](announcement.md)
- [Documentation index](README.md)
