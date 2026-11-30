# Building and Using the Community Execution Environment Images

This page covers the available images, how to build and use them, and how to verify released image SBOMs. For maintainer and release documentation, see the [execution environment documentation index](README.md).

## Available images

| Image | Description |
| --- | --- |
| [`community-ee-minimal`](https://github.com/orgs/ansible-community/packages/container/package/community-ee-minimal) | `ansible-core` with no collections |
| [`community-ee-base`](https://github.com/orgs/ansible-community/packages/container/package/community-ee-base) | `ansible-core` with the `ansible.posix`, `ansible.utils`, and `ansible.windows` collections |

## About Execution Environments

Execution environments (EEs) are container images that provide the environment for running your Ansible commands and playbooks.
They include the Ansible collections, packages, and dependencies needed to run Ansible modules and playbooks.

They can be used by [AWX](https://github.com/ansible/awx), [Automation Controller](https://docs.ansible.com/automation-controller/latest/html/administration/index.html) (previously known as Tower), and [ansible-navigator](https://github.com/ansible/ansible-navigator).

You can build them with [ansible-builder](https://github.com/ansible/ansible-builder/) using [Docker or Podman](https://docs.ansible.com/projects/builder/en/latest/usage/#container-runtime) and the [execution environment definitions](https://docs.ansible.com/projects/builder/en/latest/definition/) provided by this repository.

> [!WARNING]
> Execution environment images provided by this repository are tailored for development, testing, and CI purposes.
> **They are maintained by the community and are not supported by Red Hat**: they can and will break or run out of maintenance.
> Do not use these images for production!

You are encouraged to use (or fork) the examples provided here to learn how to build and customize your own execution environment.

## Building and using images from this repository

The following example assumes a Fedora-based system. Adjust the package installation for your platform.

From the repository root:

```bash
dnf -y install podman
pip install --user ansible-builder ansible-navigator

cd execution-environments/community-ee-base

ansible-builder build -v 3 -t community-ee-base:latest

ansible-navigator -v --mode stdout --pull-policy never \
    --execution-environment-image community-ee-base:latest \
    run tests.yml
```

## Verifying released image SBOMs

Released images include SPDX JSON SBOM attestations. Use `gh attestation verify`
with the immutable digest of the image you want to verify. The example below
requires `skopeo` and the GitHub CLI (`gh`):

```bash
IMAGE_DIGEST="$(skopeo inspect --format '{{.Digest}}' \
    docker://ghcr.io/ansible-community/community-ee-base:latest)"
gh attestation verify \
    "oci://ghcr.io/ansible-community/community-ee-base@${IMAGE_DIGEST}" \
    --repo ansible-community/images \
    --predicate-type https://spdx.dev/Document/v2.3
```

## Related documentation

- [Maintenance](maintenance.md)
- [Release process](release-process.md)
- [Release announcements](announcement.md)
- [Documentation index](README.md)
