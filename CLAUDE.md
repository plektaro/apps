<!-- SPDX-License-Identifier: MIT -->
# CLAUDE.md – plektaro apps

Rules for working in this repository. This file is public: nothing personal goes here.

## What this is

The apps of plektaro – one Flutter app for macOS, iOS, Linux, Android and Windows. A falkOSS project. The README has
the purpose and the licence boundary; there is no app yet.

## Principles

- **Everything included:** one edition, every feature free; no paid tiers, licence keys or unlocks.
- **No telemetry.** Only connections that are technically needed or that users start themselves.
- **On the open interface only:** plektaro's API (`api/openapi.json`, MIT) or an MIT SDK – never code of plektaro's
  program, which is AGPL.
- The same functions on every platform; mobile can do what desktop can.
- Platforms as in falkoss/starterpack `docs/practices.md` ("Platforms").

## Licences

- Everything here: **MIT**, an SPDX header in every own source file; REUSE checked in CI.
- App icons, once there are any, are copies from plektaro/brand under CC BY-ND 4.0 – update them by copying, never
  edit them here.

## Rules

- English in code, docs and commits; commits signed off (`git commit -s`).
- No personal data in tracked files (names, paths like `/Users/…`, hostnames, keys, passwords).
- Claims need a source; unverified statements are marked **OPEN**.
- Dependencies exact (`pubspec.lock` checked in) and at least 14 days old.
- What users notice goes into `CHANGELOG.md` under `[Unreleased]`, in the commit that changes it.

## Releases

A tag `vX.Y.Z` on a commit of `main` that passed CI runs `.github/workflows/release.yml`, which waits once for a
maintainer's approval. It refuses while there is no app; building, signing and publishing the apps is **OPEN**. Before the
first tag the environment `release` needs a reviewer (falkoss/starterpack, `docs/setup.md`, step 10).
