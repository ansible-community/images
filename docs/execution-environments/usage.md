# Using the Community execution environment images

This page covers the available images, how to verify released image SBOMs, and how to use these images. 
For maintainer and release documentation, see the [execution environment documentation index](README.md).

## About Execution Environments

Execution environments (EEs) are container images that provide the environment for running your Ansible commands and playbooks.
You can build a custom EE that includes the Ansible collections, packages, and dependencies you need to run Ansible modules and playbooks.

You can use EEs with [AWX](https://github.com/ansible/awx) and [ansible-navigator](https://github.com/ansible/ansible-navigator).

**Note** For Red Hat Ansible Automation Platform, use or customize the Red Hat EEs only.

You can build EEs with [ansible-builder](https://github.com/ansible/ansible-builder/) using [Docker or Podman](https://docs.ansible.com/projects/builder/en/latest/usage/#container-runtime) and the [execution environment definitions](https://docs.ansible.com/projects/builder/en/latest/definition/) provided by this repository.

> [!WARNING]
> Execution environment images provided by this repository are tailored for development, testing, and CI purposes.
> **They are maintained by the community and are not supported by Red Hat**: they can and will break or run out of maintenance.
> Do not use these images for production!

You are encouraged to fork the examples provided here to learn how to build and customize your own execution environment.

## Available images

| Image | Description |
| --- | --- |
| [`community-ee-minimal`](https://github.com/orgs/ansible-community/packages/container/package/community-ee-minimal) | `ansible-core` with no collections |
| [`community-ee-base`](https://github.com/orgs/ansible-community/packages/container/package/community-ee-base) | `ansible-core` with the `ansible.posix`, `ansible.utils`, and `ansible.windows` collections |

## Accessing Community EE images

You can download the community-provided execution environment images from the links in the above table.
After you download, use the following steps to verify the SBOMs.

### Verifying released image SBOMs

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

## Building EE images from this repository

You can optionally build your own EE images based on the build files in this repository.

The following example shows how to build your own images based on the build files in this repository. 
The example assumes a Fedora-based system. Adjust the package installation for your platform.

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



## Related documentation

- [Maintenance](maintenance.md)
- [Release process](release-process.md)
- [Release announcements](announcement.md)
- [Documentation index](README.md)
