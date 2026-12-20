<div align="center">

# Zenolith Nightly

Test builds of [Zenolith](https://github.com/dotnomi/zenolith), a native image editor for Linux,
built from every change on `main`.

[![Latest nightly](https://img.shields.io/github/v/release/dotnomi/zenolith-nightly?label=latest%20nightly&color=7c3aed)](https://github.com/dotnomi/zenolith-nightly/releases/latest)
[![Built](https://img.shields.io/github/release-date/dotnomi/zenolith-nightly?label=built)](https://github.com/dotnomi/zenolith-nightly/releases/latest)
[![Ubuntu PPA](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fapi.launchpad.net%2Fdevel%2F~dotnomi%2F%2Barchive%2Fubuntu%2Fzenolith-nightly%3Fws.op%3DgetBuildRecords%26ws.size%3D1&query=%24.entries%5B0%5D.buildstate&label=Ubuntu%20PPA&color=e95420&logo=ubuntu)](https://launchpad.net/~dotnomi/+archive/ubuntu/zenolith-nightly)
[![Fedora COPR](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fcopr.fedorainfracloud.org%2Fapi_3%2Fpackage%3Fownername%3Ddotnomi%26projectname%3Dzenolith-nightly%26packagename%3Dzenolith%26with_latest_build%3Dtrue&query=%24.builds.latest.state&label=Fedora%20COPR&color=51a2da&logo=fedora)](https://copr.fedorainfracloud.org/coprs/dotnomi/zenolith-nightly/)
[![CI](https://github.com/dotnomi/zenolith/actions/workflows/ci.yml/badge.svg)](https://github.com/dotnomi/zenolith/actions/workflows/ci.yml)
[![License](https://img.shields.io/github/license/dotnomi/zenolith-nightly)](LICENSE)

**[Download latest](https://github.com/dotnomi/zenolith-nightly/releases/latest)** ·
[All builds](https://github.com/dotnomi/zenolith-nightly/releases) ·
[Main repository](https://github.com/dotnomi/zenolith) ·
[Stable releases](https://github.com/dotnomi/zenolith/releases)

</div>

> [!WARNING]
> Nightly builds contain the newest changes and can be unstable. Keep backups of your images.
> For everyday use, install a [stable release](https://github.com/dotnomi/zenolith/releases).

## Contents

- [Install](#install)
- [Older builds](#older-builds)
- [Report a bug](#report-a-bug)

## Install

Open the [latest build](https://github.com/dotnomi/zenolith-nightly/releases/latest) and download one of these files:

| File | Use it on |
|---|---|
| `…-x86_64.AppImage` | any Linux, no installation needed |
| `…-ubuntu24.04-amd64.deb` | Ubuntu 24.04, Zorin OS 18, Linux Mint 22 |

**AppImage**

```bash
chmod +x Zenolith-nightly-*-x86_64.AppImage
./Zenolith-nightly-*-x86_64.AppImage
```

**Debian package**

```bash
sudo apt install ./Zenolith-nightly-*-ubuntu24.04-amd64.deb
```

Installing a stable release later replaces the nightly build.

## Older builds

Every build stays available on the [releases page](https://github.com/dotnomi/zenolith-nightly/releases).
Builds are named after the time (UTC) and the commit they were built from, e.g.
`nightly-20261220-0228-783ba26`, so the newest one is always at the top.

## Report a bug

Open an issue in the [main repository](https://github.com/dotnomi/zenolith/issues) and name your
build. You find it under *Help → What's New* or with `zenolith --version`.
