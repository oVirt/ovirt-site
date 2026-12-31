---
title: Adding a project to the master snapshot repository
authors:
  - sandrobonazzola
---

# About the oVirt master snapshot repository

The [oVirt master snapshot repository](https://resources.ovirt.org/pub/ovirt-master-snapshot/rpm/)
is meant to provide the latest build from merged patches for all the subprojects within the oVirt project.

The builds included in this repository are pre-release builds for testing purposes, not suited for production.

Packages are built by GitHub Actions within each subproject and published to
resources.ovirt.org by the shared
[publish-rpms workflow](https://github.com/oVirt/ovirt-workflows/blob/main/.github/workflows/publish-rpms.yml).

For using these pre-production builds, please refer to [Install nightly oVirt master snapshot](/develop/dev-process/install-nightly-snapshot.html).

# Adding a new sub-project to the master snapshot repository

This procedure assumes the source code is hosted on GitHub or correctly mirrored from Gerrit to GitHub.

This procedure requires:
- **administrator** access level to the sub-project within the oVirt GitHub organization

If you are not an administrator you can open an issue within the subproject and request `@oVirt/admins` as a reviewer.
Existing administrators will review and either approve or deny the request.

## Procedure for adding the project

- Add a build workflow to your sub-project that produces RPMs as exported artifacts
  (you can look at existing sub-projects such as
  [ovirt-engine](https://github.com/oVirt/ovirt-engine/blob/master/.github/workflows/build.yml)
  for a reference implementation).

- Extend the build workflow matrix to cover all supported distributions and
  architectures (currently el9, el9s, el10 and el10s, x86_64).

- Invoke the shared
  [publish-rpms workflow](https://github.com/oVirt/ovirt-workflows/blob/main/.github/workflows/publish-rpms.yml)
  from your build workflow so the produced RPMs are uploaded to the
  `ovirt-master-snapshot` repository on resources.ovirt.org.

- Make sure the required secrets (`SSH_USERNAME_FOR_RESOURCES_OVIRT_ORG`,
  `SSH_KEY_FOR_RESOURCES_OVIRT_ORG` and
  `KNOWN_HOSTS_FOR_RESOURCES_OVIRT_ORG`) are available for the repository,
  requesting them from `@oVirt/admins` if needed.

- Add the repository to the [repoclosure](https://github.com/oVirt/ovirt-release/blob/main/.github/workflows/repoclosure.yml)
  checks in the ovirt-release repository, so broken dependencies are detected
  early.

If you need help, feel free to reach out to the [devel@ovirt.org](https://lists.ovirt.org/hyperkitty/list/devel@ovirt.org/) mailing list.
