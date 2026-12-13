# Changelog

All notable changes to the Acorn Converter project will be documented here.

## Unreleased — 13 December 2026

### Added

- Initial project definition, functional requirements and proposed technical architecture in `README.md`.
- Incremental development and acceptance plan in `ROADMAP.md`.
- MIT licence for original project code and documentation.
- Initial changelog recording the project baseline.

### Existing baseline

- Repository contains `test/test.bas`, a minimal line-numbered BBC BASIC fixture (`10 PRINT "Hello world"`).
- Existing Acorn recovery repositories remain separate reference projects.
- [Acorn WAV to BASIC](https://github.com/bondandpollard/acorn-wav-to-basic) v0.2.0 provides the MIT-licensed Python reference decoder, JavaScript browser decoder and [published visualiser](https://bondandpollard.github.io/acorn-wav-to-basic/web/). Existing recovery and regression evidence is documented in that repository.

### Changed

- Updated the project definition and roadmap to identify the existing JavaScript decoder and regression tests as the foundation for Stage 1, rather than starting the WAV-to-BASIC implementation from scratch.

### Status

No conversion engine, browser interface, automated regression suite or deployed application has yet been implemented in this repository. All six conversion operations are planned. No software release version or passing-test claim has been assigned.
