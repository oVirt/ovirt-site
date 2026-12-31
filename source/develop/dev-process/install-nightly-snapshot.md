---
title: Install nightly snapshot
authors:
  - sandrobonazzola
  - jasperb
---

# Install nightly oVirt master snapshot

The oVirt master snapshot repository provides the latest builds from merged
patches of all oVirt subprojects. These are pre-release builds for testing
purposes, not suited for production.

## CentOS Stream 9

For CentOS Stream 9 you need to run:

```bash
dnf install -y https://resources.ovirt.org/pub/ovirt-master-snapshot/rpm/el9s/ovirt-release-master.rpm
```

## CentOS Stream 10

For CentOS Stream 10 you need to run:

```bash
dnf install -y https://resources.ovirt.org/pub/ovirt-master-snapshot/rpm/el10s/ovirt-release-master.rpm
dnf install -y epel-release
```

## Next steps

Once the repository is enabled you can choose to install the:

*   Minimal Host + Self-Hosted Engine, `dnf install -y ovirt-hosted-engine-setup`
*   A minimal host, `dnf install -y ovirt-host`

RHEL and derivates are explained [here](/download/install_on_rhel.html).
