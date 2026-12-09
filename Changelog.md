# Change log for Docker-cheatset

## 0.26.0 2026-12-09 maintenance release

- Bumped Docker base image from `ruby:4.0.9-slim-trixie` to `ruby:4.0.10-slim-trixie`, via PR [#248](https://github.com/jonasbn/docker-cheatset/pull/248) from @dependabot

- Bumped `sqlite3` from `2.9.6` to `2.10.2`, via PR [#246](https://github.com/jonasbn/docker-cheatset/pull/246) from @dependabot

- Bumped `nokogiri` from `1.19.4` to `1.19.5`, via PR [#243](https://github.com/jonasbn/docker-cheatset/pull/243) from @dependabot

- Bumped `zizmorcore/zizmor-action` from `0.8.0` to `0.9.2`, via PR [#241](https://github.com/jonasbn/docker-cheatset/pull/241), [#250](https://github.com/jonasbn/docker-cheatset/pull/250) from @dependabot

- Bumped `rojopolis/spellcheck-github-actions` from `0.68.0` to `1.0.0`, via PR [#242](https://github.com/jonasbn/docker-cheatset/pull/242), [#249](https://github.com/jonasbn/docker-cheatset/pull/249) from @dependabot

- Bumped `docker/login-action` from `4.7.0` to `4.8.0`, via PR [#240](https://github.com/jonasbn/docker-cheatset/pull/240) from @dependabot

- Standardized the `zizmor` GitHub Actions workflow to match the setup used across other repositories, via PR [#245](https://github.com/jonasbn/docker-cheatset/pull/245)

- Updated `docs/TODO.md` with verified findings on the haml 6+ `escape_html` issue and next steps for lifting the haml pin, via PR [#244](https://github.com/jonasbn/docker-cheatset/pull/244)

## 0.25.0 2026-11-02 maintenance release

- Bumped Docker base image from `ruby:4.0.8-slim-trixie` to `ruby:4.0.9-slim-trixie`, via PR [#236](https://github.com/jonasbn/docker-cheatset/pull/236) from @dependabot

- Bumped `crass` from `1.0.7` to `1.0.8`, which fixes a moderate security issue in the tokenizer (GHSA-pq4g-8rxf-4g29), via PR [#238](https://github.com/jonasbn/docker-cheatset/pull/238) from @dependabot

- Bumped `rojopolis/spellcheck-github-actions` from `0.66.0` to `0.68.0`, via PR [#237](https://github.com/jonasbn/docker-cheatset/pull/237) from @dependabot

## 0.24.0 2026-10-26 maintenance release

- Bumped Docker base image from `ruby:4.0.6-slim-trixie` to `ruby:4.0.8-slim-trixie`, via PR [#216](https://github.com/jonasbn/docker-cheatset/pull/216), [#220](https://github.com/jonasbn/docker-cheatset/pull/220), [#228](https://github.com/jonasbn/docker-cheatset/pull/228), [#232](https://github.com/jonasbn/docker-cheatset/pull/232) from @dependabot

- Bumped `sqlite3` from `2.9.5` to `2.9.6` and `crass` from `1.0.6` to `1.0.7`, via PR [#230](https://github.com/jonasbn/docker-cheatset/pull/230), [#231](https://github.com/jonasbn/docker-cheatset/pull/231) from @dependabot

- Bumped `docker/login-action` from `4.5.2` to `4.7.0`, via PR [#215](https://github.com/jonasbn/docker-cheatset/pull/215), [#233](https://github.com/jonasbn/docker-cheatset/pull/233) from @dependabot

- Bumped `docker/build-push-action` from `7.3.0` to `7.4.0`, via PR [#227](https://github.com/jonasbn/docker-cheatset/pull/227) from @dependabot

- Bumped `docker/setup-buildx-action` from `4.2.0` to `4.4.1`, via PR [#219](https://github.com/jonasbn/docker-cheatset/pull/219), [#225](https://github.com/jonasbn/docker-cheatset/pull/225) from @dependabot

- Bumped `docker/setup-qemu-action` from `4.2.0` to `4.4.0`, via PR [#222](https://github.com/jonasbn/docker-cheatset/pull/222), [#226](https://github.com/jonasbn/docker-cheatset/pull/226) from @dependabot

- Bumped `zizmorcore/zizmor-action` from `0.6.1` to `0.8.0`, via PR [#217](https://github.com/jonasbn/docker-cheatset/pull/217), [#223](https://github.com/jonasbn/docker-cheatset/pull/223), [#224](https://github.com/jonasbn/docker-cheatset/pull/224), [#229](https://github.com/jonasbn/docker-cheatset/pull/229), [#234](https://github.com/jonasbn/docker-cheatset/pull/234) from @dependabot

- Bumped `rojopolis/spellcheck-github-actions` from `0.63.0` to `0.66.0`, via PR [#214](https://github.com/jonasbn/docker-cheatset/pull/214), [#218](https://github.com/jonasbn/docker-cheatset/pull/218) from @dependabot

- Added `CODEOWNERS`, via PR [#213](https://github.com/jonasbn/docker-cheatset/pull/213)

- Generalized Ruby base-image version references in `CLAUDE.md`, via PR [#221](https://github.com/jonasbn/docker-cheatset/pull/221)

## 0.23.0 2026-07-31 maintenance release

- Bumped Docker base image from `ruby:3.2.10-slim-trixie` to `ruby:4.0.6-slim-trixie`, via PR [#182](https://github.com/jonasbn/docker-cheatset/pull/182), [#206](https://github.com/jonasbn/docker-cheatset/pull/206) from @dependabot

- Bumped `cheatset` gem from `1.4.6` to `1.5.0`, via PR [#192](https://github.com/jonasbn/docker-cheatset/pull/192)

- Pinned `haml` to `~> 5.2` as a workaround for a regression introduced in `cheatset` 1.5.0: the new Haml compatibility shim does not pass `escape_html: false` to the Haml 6+ API, causing HTML in docset entries (notes, html\_notes, introduction) to render as visible literal text in Dash instead of formatted HTML. An upstream report is tracked in `docs/TODO.md`

- Added BATS testing strategy for the Docker image, via PR [#191](https://github.com/jonasbn/docker-cheatset/pull/191)

- Fixed CI failures introduced by the Ruby 4.0 upgrade, via PR [#193](https://github.com/jonasbn/docker-cheatset/pull/193)

- Added `CLAUDE.md` with codebase guidance for AI assistants

- Added a `zizmor` GitHub Actions workflow to statically audit this repository's own workflows for security issues, and hardened all workflows accordingly: added `concurrency` groups, scoped `publish.yml`'s `packages: write` permission to job level, moved the DockerHub/GHCR publish job behind a dedicated `dockerhub-release` environment so `DOCKERHUB_USERNAME`/`DOCKERHUB_TOKEN` are environment-scoped rather than plain repository secrets, and documented/named previously anonymous permissions and jobs, via PR [#209](https://github.com/jonasbn/docker-cheatset/pull/209)

- Scoped `markdownlint.yml` and `spellcheck.yml` to only trigger on relevant file changes (Markdown files and their respective config/wordlist files, including the workflow files themselves), and added `.markdownlintignore` to exclude auto-generated Claude-related files (`CLAUDE.md`, `.claude/`) from linting, via PR [#210](https://github.com/jonasbn/docker-cheatset/pull/210), [#211](https://github.com/jonasbn/docker-cheatset/pull/211), [#212](https://github.com/jonasbn/docker-cheatset/pull/212)

- Bumped `nokogiri` from `1.18.9` to `1.19.4`, via PR [#167](https://github.com/jonasbn/docker-cheatset/pull/167), [#180](https://github.com/jonasbn/docker-cheatset/pull/180), [#197](https://github.com/jonasbn/docker-cheatset/pull/197) from @dependabot

- Bumped `actions/checkout` from `6.0.2` to `7.0.1`, via PR [#188](https://github.com/jonasbn/docker-cheatset/pull/188), [#194](https://github.com/jonasbn/docker-cheatset/pull/194), [#207](https://github.com/jonasbn/docker-cheatset/pull/207) from @dependabot

- Bumped `docker/build-push-action` from `6.18.0` to `7.3.0`, via PR [#166](https://github.com/jonasbn/docker-cheatset/pull/166), [#174](https://github.com/jonasbn/docker-cheatset/pull/174), [#178](https://github.com/jonasbn/docker-cheatset/pull/178), [#183](https://github.com/jonasbn/docker-cheatset/pull/183), [#204](https://github.com/jonasbn/docker-cheatset/pull/204) from @dependabot

- Bumped `docker/login-action` from `3.7.0` to `4.5.2`, via PR [#172](https://github.com/jonasbn/docker-cheatset/pull/172), [#177](https://github.com/jonasbn/docker-cheatset/pull/177), [#184](https://github.com/jonasbn/docker-cheatset/pull/184), [#203](https://github.com/jonasbn/docker-cheatset/pull/203), [#208](https://github.com/jonasbn/docker-cheatset/pull/208) from @dependabot

- Bumped `docker/metadata-action` from `5.10.0` to `6.2.0`, via PR [#170](https://github.com/jonasbn/docker-cheatset/pull/170), [#186](https://github.com/jonasbn/docker-cheatset/pull/186), [#201](https://github.com/jonasbn/docker-cheatset/pull/201) from @dependabot

- Bumped `docker/setup-buildx-action` from `3.12.0` to `4.2.0`, via PR [#171](https://github.com/jonasbn/docker-cheatset/pull/171), [#185](https://github.com/jonasbn/docker-cheatset/pull/185), [#202](https://github.com/jonasbn/docker-cheatset/pull/202) from @dependabot

- Bumped `docker/setup-qemu-action` from `3.7.0` to `4.2.0`, via PR [#173](https://github.com/jonasbn/docker-cheatset/pull/173), [#187](https://github.com/jonasbn/docker-cheatset/pull/187), [#205](https://github.com/jonasbn/docker-cheatset/pull/205) from @dependabot

- Bumped `rojopolis/spellcheck-github-actions` from `0.58.0` to `0.63.0`, via PR [#169](https://github.com/jonasbn/docker-cheatset/pull/169), [#175](https://github.com/jonasbn/docker-cheatset/pull/175), [#189](https://github.com/jonasbn/docker-cheatset/pull/189), [#195](https://github.com/jonasbn/docker-cheatset/pull/195), [#200](https://github.com/jonasbn/docker-cheatset/pull/200) from @dependabot

## 0.22.0 2026-02-10 maintenance release

- Bumped Docker base image to: `ruby:3.2.10-slim-trixie`

## 0.21.0 2026-02-10 maintenance release

- Bumped Docker base image for Ruby 3.2.8-slim-bookworm, via PR [#161](https://github.com/jonasbn/docker-cheatset/pull/161) from @dependabot

## 0.20.0 2025-05-21 maintenance release

- Minor adjustments to build process for publishing to GitHub Container Registry (GHCR) and DockerHub via GitHub Actions

## 0.19.0 2025-05-21 maintenance release

- Improved management of the Docker image and enabled pushing to GitHub Container Registry (GHCR) via GitHub Actions

- Added some more meta-data to the Dockerfile

## 0.18.0 2025-05-21 Feature/maintenance release

- Bumped Docker base image from Ruby 3.2.6-slim-bullseye to 3.2.8-slim-bookworm

- Pinned Docker base image

- Pinned GitHub Actions

- Added build of arm64 architecture/platform as requested by @kspeeckaert via issue [#123](https://github.com/jonasbn/docker-cheatset/issues/123)

## 0.17.0 2024-11-10 Maintenance release

- Bumped Docker base image from Ruby 3.2.3-slim-bullseye to 3.2.6-slim-bullseye, via PR [#108](https://github.com/jonasbn/docker-cheatset/pull/108) from @jonasbn

## 0.16.0 2024-07-18 Maintenance release

- Bumped Docker base image from Ruby 3.2.2-slim-bullseye to 3.2.3-slim-bullseye, via PR [#82](https://github.com/jonasbn/docker-cheatset/pull/82) from @snyk-bot

- Cleaned up dependencies after multiple tests and updates, dependencies might be older, but the build works.

- Changes to build to be based on `Gemfile.lock` instead of `Gemfile` so the build is more predictable

## 0.15.0 2023-07-10 Maintenance release

- Bumped dependencies:
  - sanitize from version 6.0.1 to 6.0.2
  - nokogiri to 1.15.3
  - racc to 1.7.1
  - mini_portile2 to 2.8.2
  - All via PR [#63](https://github.com/jonasbn/docker-cheatset/pull/63) from @dependabot

- Bumped dependency: nokogiri from version 1.14.0 to 1.14.3, via PR [#60](https://github.com/jonasbn/docker-cheatset/pull/60) from @dependabot

## 0.14.0 2023-04-07 Maintenance release

- Bumped from Ruby 3.2.1-slim-bullseye to 3.2.2-slim-bullseye, via PR [#59](https://github.com/jonasbn/docker-cheatset/pull/59) from @dependabot

## 0.13.0 2023-04-06 Maintenance release

- Bumped from Ruby 3.2.0-slim-bullseye to 3.2.1-slim-bullseye, via PR [#56](https://github.com/jonasbn/docker-cheatset/pull/56) from @dependabot

- Bumped dependency: sanitize from version 6.0.0 to 6.0.1, via PR [#55](https://github.com/jonasbn/docker-cheatset/pull/55) from @dependabot

## 0.12.0 2023-01-04 Maintenance release

- Bumped from Ruby 3.1.3-slim-bullseye to 3.2.0-slim-bullseye, via PR [#52](https://github.com/jonasbn/docker-cheatset/pull/52) from @dependabot

- Added `Gemfile.lock` to Docker image generation

- Bumped Bundler version in `Gemfile.lock`

- Renamed example file from `samble.rb` to `sample.rb`, thanks to @suredream who patched cheatset via PR [#39](https://github.com/Kapeli/cheatset/pull/39), I believe I am the one who introduced this spelling error, both in my own repository and in the cheatset repository

## 0.11.0 2022-12-03 Maintenance release

- Bumped from Ruby 3.1.2-slim-bullseye to 3.1.3-slim-bullseye, via PR [#49](https://github.com/jonasbn/docker-cheatset/pull/49) from @dependabot

- Bumped from Ruby 3.1.1-slim-bullseye to 3.1.2-slim-bullseye, via PR [#38](https://github.com/jonasbn/docker-cheatset/pull/38) from @dependabot

## 0.10.0 2022-02-21 Maintenance release

- Bumped from Ruby 3.1.0-slim-bullseye to 3.1.1-slim-bullseye, via PR [#32](https://github.com/jonasbn/docker-cheatset/pull/32) from @dependabot

## 0.9.0 2022-02-02 Maintenance release

- `cheatset` has been updated with a bug fix release: [1.4.6](https://rubygems.org/gems/cheatset/versions/1.4.6) for details please see the [GitHub repository](https://github.com/Kapeli/cheatset) - thanks @dependabot

- The Docker base image has been changed to a _slim_ variation, which reduces the image size significantly

## 0.8.0 2022-01-26 Maintenance release

`cheatset` has been updated with a bug fix release: [1.4.5](https://rubygems.org/gems/cheatset/versions/1.4.5) for details please see the [GitHub repository](https://github.com/Kapeli/cheatset) - thanks @dependabot

- Changed Docker base image from from Ruby 3.1.0-buster to 3.1.0-bullseye. Meaning we are changing from Debian 10 to Debian 11. This aims to decrease the exposure to number of known vulnerabilities.

Data from Snyk

- ruby.3.1.0-buster (388 vulnerabilities), by severity
  - 6 critical
  - 42 high
  - 68 medium
  - 272 low

[Report from Snyk](https://snyk.io/advisor/docker/ruby/3.1.0-bullseye), 29 days old at the time of writing

- ruby:3.1.0-bullseye (196), by severity
  - 29 high
  - 35 medium
  - 132 low

Manual scan:

- ruby:3.1.0-bullseye (196), by severity
  - 11 critical
  - 18 high
  - 35 medium
  - 132 low

This does increase the number of critical issues, but it decreases the total of vulnerabilities.

## 0.7.0 2022-01-04 Maintenance release

- Bumped from Ruby 3.0.3-buster to 3.1.0-buster, via PR [#24](https://github.com/jonasbn/docker-cheatset/pull/24) from @dependabot

## 0.6.0 2021-12-01 Maintenance release

- Bumped from Ruby 3.0.2-buster to 3.0.3-buster, via PR [#19](https://github.com/jonasbn/docker-cheatset/pull/19) from @dependabot

## 0.5.0 2021-11-12 Maintenance release

- `cheatset` gem updated to version [1.4.4](https://rubygems.org/gems/cheatset/versions/1.4.4) via PR [#18](https://github.com/jonasbn/docker-cheatset/pull/18) from @holyjak

## 0.4.0 2021-10-14 Maintenance release

- `cheatset` gem updated to version [1.4.3](https://rubygems.org/gems/cheatset/versions/1.4.3). [My upstream PR](https://github.com/Kapeli/cheatset/pull/35) was accepted and the deprecated URI and `cheatset` now works with Ruby 3

- Pinned the version of `cheatset` as recommended in this [blog post by Florin Lipan](https://lipanski.com/posts/dockerfile-ruby-best-practices#3-pin-your-application-dependencies)

- @dependabot provided a PR [#12](https://github.com/jonasbn/docker-cheatset/pull/12) updating Ruby base image from 2.7-buster to 3.0.2-buster

## 0.3.0 2021-02-07 Maintenance release

- Bumped from Ruby 2.6.6-stretch to 2.7-buster, via PR [#3](https://github.com/jonasbn/docker-cheatset/pull/3)

- Warnings on URI being deprecated, have created [a PR upstream](https://github.com/Kapeli/cheatset/pull/35) exchanging URI for CGI as [per recommendation from the documentation](https://rubyapi.org/2.7/o/uri/escape). `cheatset` version 1.4.2 does not work with Ruby 3

## 0.2.0 2020-06-06 Maintenance release

- @dependabot provided a PR [#1](https://github.com/jonasbn/docker-cheatset/pull/1) updating Ruby base image from 2.5-stretch to 2.6.6-stretch

## 0.1.0 2020-05-10 Feature release

- Initial release
- Basic use case for generation of documentation sets implemented, meaning support for the `generate` command
