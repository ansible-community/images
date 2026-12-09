# Ansible Community Execution Environment Images

This repository contains execution environment container image definitions and supporting tooling maintained by the Ansible community.

## Execution environments

The [`execution-environments/`](execution-environments/) directory contains definitions for the community Ansible execution environments (EEs), built with [ansible-builder](https://github.com/ansible/ansible-builder/).

The repository currently provides the build files for:

* `community-ee-minimal` - A small EE including the latest `ansible-core` version.
* `community-ee-base` - An EE including the latest `ansible-core` version and a small set of common collections.

See [`Using Community execution environment images`](docs/execution-environments/usage.md) for image contents, SBOM verification, and usage guidelines. 
See [`docs/execution-environments/`](docs/execution-environments/) for maintenance, release, and announcement documentation.

Released images are published to GHCR with SPDX SBOM attestations at the following locations:

* [`community-ee-minimal`](https://github.com/orgs/ansible-community/packages/container/package/community-ee-minimal)
* [`community-ee-base`](https://github.com/orgs/ansible-community/packages/container/package/community-ee-base)


> [!WARNING]
> Execution environment images provided by this repository are tailored for development, testing, and CI purposes.
> **They are maintained by the community and are not supported by Red Hat**: they can and will break or run out of maintenance.
> Do not use these images for production!

You are encouraged to fork these definitions to build and customize your own execution environment.

## `ansible-test` images

The `ansible-test` images have moved to [ansible-community/ansible-test-images](https://github.com/ansible-community/ansible-test-images). This repository keeps only a [redirect notice](ansible-test/README.md) for them.

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for contribution guidance.

## Maintaining

We welcome new maintainers for these EEs. See [`maintenance.md`](docs/execution-environments/maintenance.md) for details.
