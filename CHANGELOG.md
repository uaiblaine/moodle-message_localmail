# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com), and this
project adheres to [Semantic Versioning](https://semver.org).

## [Unreleased]

Version 2026122400.

### Fixed

- **A sender that Moodle disguises is no longer delivered under the real account.** With blind
  marking on, core sends the graders a notice from "Participant 5" that still carries the
  student's id, and Local Mail showed the student's name and picture. The same happened to the
  grader in the notice to the student, and to the administrator in a course badge notice. When
  the name or the address of the sender differs from the account's own, the *System sender
  account* now stands in for it; while that setting is empty the notification is skipped and
  reported with `debugging()`. Messages delivered before this version are not changed.
- **A notification no longer leaves a copy in the Sent folder of the account it was sent from.**
  A student who submitted found there one message for each notified grader, even when the
  assignment hides the graders. Copies delivered before this version stay.
- The README and `CLAUDE.md` said that delivery depends on `local/mail:usemail`. It depends on
  reading mail, which `local/mail:viewmail` grants too: to stop deliveries, remove both.

### Changed

- The privacy statement and the description of the *System sender account* setting say the above.
- Release zips and GitHub downloads now carry `lang/pt_br`, with every other language in the
  repository: many sites install straight from GitHub. The package for the Moodle plugins
  directory stays English-only and is built apart.

## [1.4.0] - 2026-10-29

Version 2026100902. Requires Local Mail 2.18.3 (version 2026102901 or later).

### Changed

- **A notification reaches a recipient who can read mail in the course but not write**,
  version 2026100902, such as a student in a frozen course. Local Mail 2026102901 split its
  course access into reading (`local/mail:viewmail`) and writing (`local/mail:usemail`), and
  context freezing denies the second; delivery now checks the first, so a frozen course's
  notifications land in its read-only mailbox instead of being skipped. Requires `local_mail`
  2026102901.
- The README states the delivery rule as reading, not using, mail in the course, and names
  Local Mail v2.18.3 as the dependency.

## [1.3.1] - 2026-10-23

### Fixed

- The README named the moodle.org release of Local Mail as the dependency and called any
  2.18.1 or later enough. This plugin requires this fork's Local Mail, version 2026100800
  or later: the moodle.org release lacks the message component field written on every
  delivery and carries a lower version number, so Moodle refuses the pair. The README now
  names `local_mail`, the fork and the version.

### Added

- A `LICENSE` file beside `COPYING.txt`, as the plugins directory requires a licence file
  in the package.
- README sections *Settings*, *Capabilities* (none of its own), *Data stored* (no tables,
  no personal data of its own; delivered notifications are Local Mail messages under Local
  Mail's provider) and *Translations*.
- `tests/marketplace_readiness_test.php`, the fleet's file-reading check of the plugins
  directory guidelines, and `mutations/gates.conf` (left out of the package).

### Changed

- Every language pack except English stays in the repository but leaves the release
  package: `lang/pt_br` and upstream's `lang/ca`, `lang/es`, `lang/eu` and `lang/gl`. The
  plugins directory accepts only English strings in a package, and translations reach
  sites through AMOS.

## [1.3.0] - 2026-10-09

### Added

- **Moodle 4.5 to 5.3.** Declared `$plugin->supported = [405, 503]`. The ceiling tracks
  the Local Mail dependency, which declares the same range since it merged upstream 2.18,
  rather than the newest core release; a 5.03 CI job runs the full PHP x DB matrix and the
  older branches run one database. `$plugin->requires` rises to Moodle 4.5 for the same
  reason: Local Mail no longer installs on anything older. The declared dependency is
  Local Mail 2026100800 (2.18.1), the first release that supports 5.3.

- **Message provenance.** Delivered notifications now record the component that asked for
  them — `mod_forum`, `mod_assign`, `moodle` — on the Local Mail message itself. This is what
  lets the mailbox tell generated mail from mail a person wrote, and it is the whole of this
  plugin's share of Local Mail's categories and retention policy; everything else about that
  feature lives there. The originating component is stored rather than this plugin's own name,
  because the mailbox does not care which transport delivered the message. Local Mail keeps
  the field write-once, so a reply to a delivered notification stays ordinary human mail.
  Requires Local Mail 2026081302 or later: against an older release the new assignment
  would create a dynamic property and emit a deprecation on every delivery.

- **System sender account** setting. Core sends many genuinely course-scoped notifications
  from a placeholder user — course completion, quiz submission confirmations, analytics
  insights all set a real course but send from noreply or support — and those were dropped.
  Configure a username and they are delivered from that account instead. Empty by default,
  so an upgrade changes nothing until an administrator opts in.

- Privacy provider. The plugin stores no personal data of its own, so it declares
  `null_provider`: every row it produces is written through the Local Mail API into
  tables that plugin's own provider already exports and deletes.
- Brazilian Portuguese language pack.
- GitHub Actions CI, one job per supported Moodle branch.

### Changed

- A recipient who cannot use mail in the course is now skipped instead of having a message
  written into a mailbox that cannot show it. Local Mail scopes every listing to the courses
  a user is actively enrolled in, so such a row was visible to nobody.
- Every skip now reports through `debugging()` at developer level, naming the provider, so a
  site can measure what it would lose before reducing its other message outputs.

### Fixed

- A notification carrying no course id crashed the sending task. `$courseid` arrives
  as `null` rather than `0`, which the site-course guard did not catch and Local Mail's
  `course::get()` rejected with a `TypeError` — not a `moodle_exception`, so
  `message_send()` could not catch it either. Affected the async backup notice, the
  failed-task callbacks and the activity due-date reminders, and also suppressed
  e-mail delivery for the same notification.
- Guards now run before the lookups they protect, so notifications from internal
  users such as noreply are skipped instead of throwing.
- Deleted and guest users are detected by their deleted flag rather than by a
  non-positive id, which Local Mail never returns for them.
- A failed delivery no longer leaves its database transaction open for the rest of
  the request, which previously discarded every write that followed it.
- An attachment dropped by Local Mail over its size limit now reports a debugging
  notice instead of disappearing silently.
- The processor no longer fails when no user is authenticated.

## [1.2] - 2025-05-08

### Fixed

- Compatibility with Local Mail v2.15+.

## [1.1] - 2025-04-14

### Fixed

- Compatibility with Local Mail v2.13+.

## [1.0] - 2024-01-30

### Added

- Process notifications originated from courses and sent by real users.
