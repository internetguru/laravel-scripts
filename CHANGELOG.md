# Change Log
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).

## [Unreleased]

## [1.21.0] - 2027-01-01

_Stable release based on [1.21.0-rc.1]._

## [1.21.0-rc.1] - 2027-01-01

### Changed

- The guidelines ask for less waiting: one review at the end of a task, only a few test files for a change of texts, one test run at a time, and a commit only after the test summary was read.
- The guidelines tell the agent to fix problems found in its own work right away when the fix is obvious, instead of discussing them first.

## [1.20.0] - 2026-12-27

_Stable release based on [1.20.0-rc.1]._

## [1.20.0-rc.1] - 2026-12-27

## [1.19.0] - 2026-12-22

_Stable release based on [1.19.0-rc.1]._

## [1.19.0-rc.1] - 2026-12-22

### Changed

- Agents open and link local pages only under the network IP with the port, no longer under `localhost` as well, so every link also works on external devices.

## [1.18.0] - 2026-12-22

_Stable release based on [1.18.0-rc.1]._

## [1.18.0-rc.1] - 2026-12-22

### Changed

- Agents run `flow --pull` before a task without asking; every other Flow command and `git push` still need the user's approval.
- Agents get a review for a diff over about 150 lines, for authorization, payments or migrations, for a new or redesigned screen, or when the user asks, and no longer for smaller changes.
- At the end of a task, agents update only the Considerations the task affected, in the repositories it changed, and name the items they added.
- After a package update, agents run the affected test files and leave the full suite to the developer.
- Agents discuss the approach first only for new features, real design choices, changes to a public API or stored data, and steps that are hard to undo; a clear, small task they do right away and report.
- The frontend skill lists every `x-ig::` component of laravel-common, grouped by use.
- Agents start the Vite dev server themselves when a task needs it and it is not running, and stop only a server they started.
- Agents open and link local pages under both the network IP and `localhost`, with the port, so the pages also work on external devices.

## [1.17.0] - 2026-12-21

_Stable release based on [1.17.0-rc.1]._

## [1.17.0-rc.1] - 2026-12-21

### Changed

- At the end of every task, agents review the Considerations of each repository the task touched and bring them up to date, and record a follow-up that is not carried out right away instead of waiting until the user postpones it.

## [1.16.0] - 2026-12-12

_Stable release based on [1.16.0-rc.1]._

## [1.16.0-rc.1] - 2026-12-12

### Changed

- The frontend skill notes that laravel-common 12 drops the helpers for `<i>` icons.

## [1.15.0] - 2026-12-12

_Stable release based on [1.15.0-rc.1]._

## [1.15.0-rc.1] - 2026-12-12

### Added

- The AI guidelines ask to settle the order of multi-step work before the first step, and again when the plan changes: each step after what it needs, each change by one route, and what is hard to undo or reaches others last.

### Changed

- With laravel-common 11.3 or later, the AI guidelines render icons with `x-ig::icon` instead of registering them in `fontawesome-init.js`, and treat `<i>` icons as deprecated.

## [1.14.0] - 2026-11-28

_Stable release based on [1.14.0-rc.1]._

## [1.14.0-rc.1] - 2026-11-28

### Added

- The AI guidelines say where to read their `laravel-scripts` version and branch, and the newer copy of a shared rule wins wherever it is placed, while project-specific rules still win over shared ones.
- The README shows how to link a parent directory to a `laravel-scripts` checkout to use the current rules in every project.

## [1.13.0] - 2026-11-26

_Stable release based on [1.13.0-rc.1]._

## [1.13.0-rc.1] - 2026-11-26

### Changed

- The shared PHPStan rules read model columns from the `internetguru/*` package migrations as well, so an application no longer needs copies of them for Larastan.

## [1.12.0] - 2026-11-26

_Stable release based on [1.12.0-rc.1]._

## [1.12.0-rc.1] - 2026-11-26

### Fixed

- `composer run migrate:fresh` stops the queue and the scheduler while it recreates the SQLite database, which they corrupted by writing to it, reloads Octane's workers onto the new file, says so when the two do not start again, and runs without a terminal, so an agent can use it; extra arguments go to `migrate:fresh`.

## [1.11.0] - 2026-11-23

_Stable release based on [1.11.0-rc.1]._

## [1.11.0-rc.1] - 2026-11-23

### Changed

- The `ig-flow` skill is shorter: the shared rules and common commands, a Flow 3 versus Flow 4 table for what differs, and Flow's own help for anything else.
- The shared PHPStan workflow checks out the code with `actions/checkout@v5`, so runs no longer warn that Node.js 20 is deprecated.

## [1.10.0] - 2026-11-22

_Stable release based on [1.10.0-rc.1]._

## [1.10.0-rc.1] - 2026-11-22

### Changed

- The shared PHPStan rules include Carbon's extension, so Carbon macros such as `toDisplayTimezone()` are known; drop their entries from the project's baseline after updating.
- The Flow and changelog rules apply only to repositories that use them: agents skip Flow where there is no `VERSION` file and `dev` branch, and write no changelog where there is no `CHANGELOG.md`.

## [1.9.0] - 2026-11-22

_Stable release based on [1.9.0-rc.1]._

## [1.9.0-rc.1] - 2026-11-22

### Changed

- Agents commit finished, checked changes on their own; pushing and releasing still need approval.

## [1.8.0] - 2026-11-19

_Stable release based on [1.8.0-rc.1]._

## [1.8.0-rc.1] - 2026-11-19

### Changed

- Agents hotfix an older major (`main-N`) by hand while Flow cannot do it.
- "Release to production" from `dev` runs the release candidate and the production release in one go when `staging` holds no unreleased candidate.
- Agents delete a merged hotfix branch, local and remote, when Flow leaves it behind.

## [1.7.0] - 2026-11-18

_Stable release based on [1.7.0-rc.1]._

## [1.7.0-rc.1] - 2026-11-18

### Added

- Shared PHPStan rules in `phpstan/ig.neon` (level 8) and a reusable GitHub workflow that every Internet Guru repository calls to run PHPStan in CI.
- `composer analyse` runs PHPStan and `composer analyse:init` writes a `phpstan.neon` with the shared rules.
- After `composer update`, a warning appears when the project has no PHPStan setup, does not include the shared rules, or has no CI workflow calling the shared one.

### Changed

- Agents run `composer analyse` before finishing and remove baseline entries once their error is fixed.

## [1.6.0] - 2026-11-13

_Stable release based on [1.6.0-rc.1]._

## [1.6.0-rc.1] - 2026-11-13

### Changed

- Agents work on the current branch without asking when it fits the task, and ask only when they would recommend another branch or the choice is ambiguous.
- Agents discuss the approach of a task until it is agreed before changing files, and end it with follow-ups ranked by significance, naming the most severe one.
- Agents describe pushing or releasing only when asked, run tests for most changes except minor edits, and the guidelines drop instructions that repeated another rule.
- For bigger tasks or on request, agents get advice and a code and UI review from the strongest model available.

## [1.5.0] - 2026-11-09

_Stable release based on [1.5.0-rc.1]._

## [1.5.0-rc.1] - 2026-11-09

### Changed

- Agents write in American English and correct British spelling they come across.
- Agents open each section of a plan with a plain-language summary before the technical details.
- Agents check the current branch again before deciding anything based on it or reporting on it.

## [1.4.0] - 2026-11-07

_Stable release based on [1.4.0-rc.1]._

## [1.4.0-rc.1] - 2026-11-07

### Changed

- Agents write changelog entries under `[Unreleased]` on feature and hotfix branches too, instead of piping them into Flow's release prompt. Requires Flow 3.3.0 or later.

## [1.3.0] - 2026-11-07

_Stable release based on [1.3.0-rc.1]._

## [1.3.0-rc.1] - 2026-11-07

### Added

- Agents record changes worth considering that are not carried out yet, such as a package or server change, in the application's README, or in `CONSIDERATIONS.md` once there are many.

## [1.2.0] - 2026-11-03

_Stable release based on [1.2.0-rc.1]._

## [1.2.0-rc.1] - 2026-11-03

### Changed

- Agents add a test only for behaviour that could break unnoticed, not for purely visual changes such as styles, icons or wording.

## [1.1.1] - 2026-11-02

### Changed

- Agents consider laravel-common or another internetguru package before building a feature in the application, and propose a new package only as a last resort.

## [1.1.0] - 2026-10-30

_Stable release based on [1.1.0-rc.1]._

## [1.1.0-rc.1] - 2026-10-30

### Changed

- The `ig-flow` skill explains a major version bump: a plain `VERSION` edit on `dev`, which Flow accepts.
- The `ig-frontend` skill puts photos and other raster images on the laravel-images disk, rendered with `<x-ig-images::img>`, and keeps `resources/images` with `Vite::asset()` for SVGs and images used from Sass or JS.

## [1.0.0] - 2026-10-29

_Stable release based on [1.0.0-rc.1]._

## [1.0.0-rc.1] - 2026-10-29

### Added

- `composer run list:scripts` lists the scripts with what each does.

### Changed

- **Breaking:** the `install` script is now `install:docker`, so it is no longer mistaken for Composer's own `install`. Require `internetguru/laravel-scripts:^1` to update.
- `composer run` lists the scripts alphabetically.

### Fixed

- `install:docker` writes `vendor/` as the current user instead of root.
- `install:docker` stays on Composer 2, like docker-ansible, instead of following the newest Composer image.
- The script descriptions added in 0.6.0 show in `composer list` and `composer help <script>`; `composer run` lists the scripts without them, since Composer reads descriptions there only from the application's own `composer.json`.

## [0.6.0] - 2026-10-29

_Stable release based on [0.6.0-rc.1]._

## [0.6.0-rc.1] - 2026-10-29

### Added

- `composer run` lists each script with a description, and the scripts also run in the short form, e.g. `composer test:php`.

## [0.5.0] - 2026-10-29

_Stable release based on [0.5.0-rc.1]._

## [0.5.0-rc.1] - 2026-10-29

### Changed

- `composer run test:php` runs only the PHP tests; the full suite, browser tests included, is `composer run test:all`.

## [0.4.4] - 2026-10-11

### Fixed

- The guidelines recommend `--no-ansi` instead of `--colors=never`, which fails in a terminal with `artisan test`.

### Changed

- `composer update` refreshes the Boost guidelines and skills by running `php artisan boost:update`.

## [0.4.3] - 2026-10-07

### Fixed

- `test:php` runs the browser tests in at most four parallel processes, since more Chromiums at once stop answering and hang the suite.

## [0.4.2] - 2026-10-06

### Fixed

- The Boost guideline lists the `test:browser` composer script instead of the removed `test:e2e`.

## [0.4.1] - 2026-10-04

### Fixed

- `test:php` runs the browser tests after the rest of the suite, so they no longer time out next to CPU-bound tests.

## [0.4.0] - 2026-10-04

_Stable release based on [0.4.0-rc.1]._

## [0.4.0-rc.1] - 2026-10-04

### Added

- `composer run test:browser` runs the Pest browser tests, and `test:php` prepares Chromium for them in the container.
- Testing rules give behaviour that runs in the browser a Pest browser test in `tests/Browser`; the local environment skill covers running and setting them up.

### Removed

- The Playwright scripts `test:e2e`, `test:e2e:ui`, `test:e2e:codegen` and `test:e2e:report`; port the specs to Pest browser tests.

## [0.3.7] - 2026-09-28

### Changed

- Flow rules merge staging into dev before every push of a staging commit, not only before a release.

## [0.3.6] - 2026-09-28

### Changed

- Flow rules commit a fix for the release candidate directly on staging instead of releasing a new candidate from dev.

## [0.3.5] - 2026-09-23

### Changed

- Frontend rules keep text readable: no text below 1rem, WCAG AA contrast, and no faded or light text to mark something as secondary.

## [0.3.4] - 2026-09-23

### Changed

- Frontend rules ask for relative units (rem, em, %, vw/vh, thin borders) instead of px.

## [0.3.3] - 2026-09-23

### Changed

- Guidelines say CI runs the full suite only on the production branch.
- Agents release work committed on staging with flow --conform, after filling in the release candidate changelog.

## [0.3.2] - 2026-09-23

### Fixed

- Guidelines call the scripts as `composer run test:php` and `composer run artisan -- …`, since Composer does not accept the bare `composer test:php` form for plugin scripts, and warn that `flow --pull` can delete a generated `docker-compose.yml`.

## [0.3.1] - 2026-09-23

### Changed

- Agents run `flow --pull` before starting a task, so coworkers' changes are in before anything is edited.

## [0.3.0] - 2026-09-23

_Stable release based on [0.3.0-rc.1]._

## [0.3.0-rc.1] - 2026-09-23

### Added

- Internet Guru guidelines and skills for Laravel Boost: `php artisan boost:update` adds them to the AI agent instructions of every application using this package.

### Changed

- `composer test:php` migrates the test database once and runs the suite in parallel when Paratest is installed, without a timeout.

## [0.2.7] - 2026-02-25

### Fixed

- Fix readme.

## [0.2.6] - 2026-01-25

### Fixed

- Add missing license.

## [0.2.5] - 2025-11-07

### Fixed

- Disable composer timeout.

## [0.2.4] - 2025-11-07

### Fixed

- Run composer inside docker.

## [0.2.3] - 2025-06-17

### Fixed

- Fix npm run dev.

## [0.2.2] - 2025-06-17

### Fixed

- Update npm to run on local IP.

## [0.2.1] - 2025-06-12

### Fixed

- Fix remove sqlite.

## [0.2.0] - 2025-06-12

_Stable release based on [0.2.0-rc.1]._

## [0.2.0-rc.1] - 2025-06-12

## [0.1.4] - 2025-06-12

### Fixed

- Fix merging scripts.

## [0.1.3] - 2025-06-12

### Fixed

- Fix namespaces.

## [0.1.2] - 2025-06-12

### Fixed

- Implement all composer script abstract methods.

## [0.1.1] - 2025-06-12

### Fixed

- Remove vendor folder from git and fix require.

## [0.1.0] - 2025-06-12

_Stable release based on [0.1.0-rc.1]._

## [0.1.0-rc.1] - 2025-06-12

## [0.0.0] - 2025-06-12

### Added

- New changelog file.

[Unreleased]: https://github.com/internetguru/laravel-scripts/compare/staging...dev
[1.21.0]: https://github.com/internetguru/laravel-scripts/compare/v1.20.0...v1.21.0
[1.21.0-rc.1]: https://github.com/internetguru/laravel-scripts/compare/v1.20.0...staging
[1.20.0]: https://github.com/internetguru/laravel-scripts/compare/v1.19.0...v1.20.0
[1.20.0-rc.1]: https://github.com/internetguru/laravel-scripts/compare/v1.19.0...staging
[1.19.0]: https://github.com/internetguru/laravel-scripts/compare/v1.18.0...v1.19.0
[1.19.0-rc.1]: https://github.com/internetguru/laravel-scripts/compare/v1.18.0...staging
[1.18.0]: https://github.com/internetguru/laravel-scripts/compare/v1.17.0...v1.18.0
[1.18.0-rc.1]: https://github.com/internetguru/laravel-scripts/compare/v1.17.0...staging
[1.17.0]: https://github.com/internetguru/laravel-scripts/compare/v1.16.0...v1.17.0
[1.17.0-rc.1]: https://github.com/internetguru/laravel-scripts/compare/v1.16.0...staging
[1.16.0]: https://github.com/internetguru/laravel-scripts/compare/v1.15.0...v1.16.0
[1.16.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.15.0
[1.15.0]: https://github.com/internetguru/laravel-scripts/compare/v1.14.0...v1.15.0
[1.15.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.14.0
[1.14.0]: https://github.com/internetguru/laravel-scripts/compare/v1.13.0...v1.14.0
[1.14.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.13.0
[1.13.0]: https://github.com/internetguru/laravel-scripts/compare/v1.12.0...v1.13.0
[1.13.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.12.0
[1.12.0]: https://github.com/internetguru/laravel-scripts/compare/v1.11.0...v1.12.0
[1.12.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.11.0
[1.11.0]: https://github.com/internetguru/laravel-scripts/compare/v1.10.0...v1.11.0
[1.11.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.10.0
[1.10.0]: https://github.com/internetguru/laravel-scripts/compare/v1.9.0...v1.10.0
[1.10.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.9.0
[1.9.0]: https://github.com/internetguru/laravel-scripts/compare/v1.8.0...v1.9.0
[1.9.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.8.0
[1.8.0]: https://github.com/internetguru/laravel-scripts/compare/v1.7.0...v1.8.0
[1.8.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.7.0
[1.7.0]: https://github.com/internetguru/laravel-scripts/compare/v1.6.0...v1.7.0
[1.7.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.6.0
[1.6.0]: https://github.com/internetguru/laravel-scripts/compare/v1.5.0...v1.6.0
[1.6.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.5.0
[1.5.0]: https://github.com/internetguru/laravel-scripts/compare/v1.4.0...v1.5.0
[1.5.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.4.0
[1.4.0]: https://github.com/internetguru/laravel-scripts/compare/v1.3.0...v1.4.0
[1.4.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.3.0
[1.3.0]: https://github.com/internetguru/laravel-scripts/compare/v1.2.0...v1.3.0
[1.3.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.2.0
[1.2.0]: https://github.com/internetguru/laravel-scripts/compare/v1.1.1...v1.2.0
[1.2.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.1.1
[1.1.1]: https://github.com/internetguru/laravel-scripts/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/internetguru/laravel-scripts/compare/v1.0.0...v1.1.0
[1.1.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v1.0.0
[1.0.0]: https://github.com/internetguru/laravel-scripts/compare/v0.6.0...v1.0.0
[1.0.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v0.6.0
[0.6.0]: https://github.com/internetguru/laravel-scripts/compare/v0.5.0...v0.6.0
[0.6.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v0.5.0
[0.5.0]: https://github.com/internetguru/laravel-scripts/compare/v0.4.4...v0.5.0
[0.5.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v0.4.4
[0.4.4]: https://github.com/internetguru/laravel-scripts/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/internetguru/laravel-scripts/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/internetguru/laravel-scripts/compare/v0.4.1...v0.4.2
[0.4.1]: https://https://github.com/internetguru/laravel-scripts/compare/v0.4.0...v0.4.1
[0.4.0]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.7...v0.4.0
[0.4.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v0.3.7
[0.3.7]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.6...v0.3.7
[0.3.6]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.5...v0.3.6
[0.3.5]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.4...v0.3.5
[0.3.4]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.3...v0.3.4
[0.3.3]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.2...v0.3.3
[0.3.2]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.1...v0.3.2
[0.3.1]: https://https://github.com/internetguru/laravel-scripts/compare/v0.3.0...v0.3.1
[0.3.0]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.7...v0.3.0
[0.3.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v0.2.7
[0.2.7]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.6...v0.2.7
[0.2.6]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.5...v0.2.6
[0.2.5]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.4...v0.2.5
[0.2.4]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.3...v0.2.4
[0.2.3]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.2...v0.2.3
[0.2.2]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.1...v0.2.2
[0.2.1]: https://https://github.com/internetguru/laravel-scripts/compare/v0.2.0...v0.2.1
[0.2.0]: https://https://github.com/internetguru/laravel-scripts/compare/v0.1.4...v0.2.0
[0.2.0-rc.1]: https://github.com/internetguru/laravel-scripts/releases/tag/v0.1.4
[0.1.4]: https://https://github.com/internetguru/laravel-scripts/compare/v0.1.3...v0.1.4
[0.1.3]: https://https://github.com/internetguru/laravel-scripts/compare/v0.1.2...v0.1.3
[0.1.2]: https://https://github.com/internetguru/laravel-scripts/compare/v0.1.1...v0.1.2
[0.1.1]: https://https://github.com/internetguru/laravel-scripts/compare/v0.1.0...v0.1.1
[0.1.0]: git diff v0.0.0..v0.1.0
[0.1.0-rc.1]: git log v0.0.0
[0.0.0]: git log v0.0.0
