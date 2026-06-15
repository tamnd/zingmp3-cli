---
title: "Installation"
description: "Install zingmp3 from a release, with go install, or from source."
weight: 20
---

## Prebuilt binaries

Every [release](https://github.com/tamnd/zingmp3-cli/releases) carries archives for Linux, macOS,
and Windows on amd64 and arm64, plus deb, rpm, and apk packages for Linux.
Download, unpack, put `zingmp3` on your `PATH`, done. The `checksums.txt`
on each release is signed with keyless [cosign](https://docs.sigstore.dev/) if
you want to verify before running.

## With Go

```bash
go install github.com/tamnd/zingmp3-cli/cmd/zingmp3@latest
```

That puts `zingmp3` in `$(go env GOPATH)/bin`, which is `~/go/bin` unless
you moved it. Make sure that directory is on your `PATH`.

## From source

```bash
git clone https://github.com/tamnd/zingmp3-cli
cd zingmp3-cli
make build        # produces ./bin/zingmp3
./bin/zingmp3 version
```

## Container image

```bash
docker run --rm ghcr.io/tamnd/zingmp3:latest --help
```

## Checking the install

```bash
zingmp3 version
```

prints the version and exits.
