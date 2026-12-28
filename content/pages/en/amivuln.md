---
title: "amivuln: which CVEs apply to this Linux host"
description: "amivuln checks a package, a file, a container or a whole Linux host for known CVEs, taking the fixes your distribution backported into account. Free, open source, no telemetry."
updated: 2026-12-27
---

A version number does not say whether you are vulnerable: distributions fix security bugs without changing the upstream version. amivuln asks your distribution's own security data, so it does not report what was already fixed, and it does show what has no fix yet.

<div class="cta"><a class="btn" href="/amivuln/installation.html">Install amivuln</a> <a class="btn ghost" href="https://github.com/nubian-ibex/amivuln">Source on GitHub</a></div>

## One command

```console
$ amivuln pcre2 --format detail
pcre2 10.47-1.fc44.1 (Fedora 44)
  CRITICAL 0   HIGH 8   MEDIUM 0   LOW 0   KEV 0   EPSS max 0.00
  Fixed in: 10.49-1.fc44  (dnf upgrade pcre2)
  Affected:
    CVE-2026-103111  HIGH   fix: 10.49-1.fc44  EPSS 0.00
    ...
result: complete
```

## What you get

- **Backports counted.** The distribution's status decides, never an upstream version range.
- **Open CVEs shown.** Where the distribution lists a CVE with no fix yet, it is reported as such.
- **No false "all clear".** If a data source fails, the result says it is incomplete and the command exits with an error.
- **Priorities.** CISA KEV and EPSS show what is being exploited, and which updates remove the most risk.
- **Hosts, containers and lists.** Installed packages, podman and docker containers, SBOMs, package lists, offline databases.
- **Made for automation.** JSON with a published schema, SARIF, CycloneDX, OpenVEX, stable exit codes and a GitHub Action.
- **Private.** No account and no telemetry. To ask about a package, only its ecosystem, name and version are sent.

## Supported distributions

Fedora, Arch Linux, Red Hat Enterprise Linux, Rocky Linux, AlmaLinux, Debian, Ubuntu, Alpine, openSUSE and Gentoo. What each one gives differs: Fedora, RHEL 10 and Rocky Linux 10 results are a lower bound, and AlmaLinux 10 results are always incomplete. [Read the details for your distribution](/amivuln/sources.html#supported-distributions).

## How accurate it is

Measured on 2026-12-27 on curl, OpenSSL and glibc or musl, against a truth built from upstream advisories and distribution source packages. It is a small sample, not a claim about every package.

| Images | amivuln: found, false, missed | Grype | Trivy |
| --- | --- | --- | --- |
| Debian 12.0 and Rocky Linux 9.3 (218 CVEs) | 214, 57, 4 | 214, 57, 4 | 187, 56, 31 |
| Ubuntu 24.04, Alpine 3.22 and AlmaLinux 9.5 (329 CVEs) | 267, 98, 62 | 315, 97, 14 | 242, 74, 87 |

On the second set amivuln still misses more than Grype, mostly because Alpine does not list CVEs that have no fix yet; the output says so. The Ubuntu and AlmaLinux numbers are from the fixes released in amivuln 1.10.2, the Alpine ones from 1.10.0. [Method, numbers and limits](/amivuln/benchmark.html).

The project has one maintainer and has not had an independent security review yet.

## Documentation

- [Quick start](/amivuln/quickstart.html)
- [User guide](/amivuln/guide.html)
- [Command reference](/amivuln/reference.html)
- [Data sources](/amivuln/sources.html)
- [JSON schema](/amivuln/json-schema.html)
- [False positives and other questions](/amivuln/faq.html)
- [Documentation in Portuguese](/amivuln/pt/)

## Project

- [Releases](https://github.com/nubian-ibex/amivuln/releases): static binaries and .deb, .rpm, .apk and Arch packages, with checksums and attestations
- [GitHub Action](https://github.com/nubian-ibex/amivuln-action)
- [Roadmap](/amivuln/roadmap.html)
- [Report a vulnerability in amivuln](https://github.com/nubian-ibex/amivuln/security/policy)

amivuln is free software under the MIT or Apache-2.0 license.
