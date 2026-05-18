# NICE.OS RPM Repositories

Welcome to the public RPM package repository mirror for **NICE.OS**.

**NICE.OS** is an operating system built using the Linux From Scratch approach and organized around RPM packages. This GitHub organization contains package specification repositories used for building and maintaining the NICE.OS package base.

## Repository purpose

The repositories in this organization provide a public, readable mirror of the NICE.OS RPM spec tree.

Canonical source:

```text
https://specs.niceos.ru/rpms
````

Project website:

```text
https://niceos.ru
```

GitHub mirror organization:

```text
https://github.com/niceos-rpms
```

## What is stored here

Each repository usually corresponds to one source package or package group and may contain:

* RPM `.spec` files
* source patches
* build-related metadata
* package maintenance history
* branches and tags mirrored from the canonical source

Example package repositories:

```text
7zip
acl
bash
binutils
bison
boost
curl
gcc
glibc
openssl
systemd
```

## Mirror status

This organization is a **read-only public mirror**.

The main source of truth is hosted at:

```text
https://specs.niceos.ru/rpms
```

Changes should be made in the canonical NICE.OS infrastructure first. GitHub repositories are synchronized from the upstream source and should not be treated as the primary development location.

## Why this mirror exists

The GitHub mirror is maintained to provide:

* public visibility of NICE.OS RPM packaging sources
* easier browsing and code search
* an additional Git endpoint for users and contributors
* improved availability if the primary repository server is temporarily unavailable
* transparent package build recipes for the NICE.OS ecosystem

## Repository layout

Most repositories follow the standard RPM packaging model:

```text
package-name/
├── package-name.spec
├── patches/
├── sources
└── additional build files
```

The exact layout may differ between packages depending on how each package is maintained.

## Contribution model

At the moment, this GitHub organization should be considered a mirror.

For package changes, fixes, rebuilds, or updates, use the canonical NICE.OS development workflow.

If you want to report an issue, suggest a package update, or discuss NICE.OS packaging, please use the main NICE.OS project resources:

```text
https://niceos.ru
```

## About NICE.OS

NICE.OS is a Linux-based operating system built with a focus on transparency, reproducible package maintenance, and a clear RPM-based package structure.

The RPM repositories published here help document how the system package set is built, updated, and maintained.

## Important note

This mirror is useful for visibility and availability, but it is not a replacement for the canonical repository server or the official NICE.OS backup infrastructure.

Canonical source:

```text
https://specs.niceos.ru/rpms
```

Mirror:

```text
https://github.com/niceos-rpms
```

Website:

```text
https://niceos.ru
```
