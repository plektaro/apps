# plektaro apps

**plektaro for desktop and mobile.** A [falkOSS](https://falkoss.org) project.

The apps of [plektaro](https://github.com/plektaro/plektaro), the shared memory of a work: browse a work's history and
branches, review and approve changes, and sign approvals with your own key – against a plektaro server, through a
relay or on the device. One Flutter app for macOS, iOS, Linux, Android and Windows.

plektaro is at its very beginning: this repository holds no app yet. **OPEN:** the first screens, and whether the apps
talk only to plektaro's API or also carry a local-first core through an MIT SDK (as aktujo's apps do).

## The licence boundary

The apps use only what is open for any client: plektaro's API, described in `api/openapi.json` of the main repository
(MIT), and – if there is one – an SDK under MIT. No code of plektaro's program (server, relay, terminal interface),
which is AGPL-3.0-or-later, goes into this repository.

## Licence

[MIT](LICENSE), so the apps can be published in the app stores; an SPDX header in every source file
([REUSE](https://reuse.software)).
