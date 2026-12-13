# Acorn Converter — Development Roadmap

**Baseline:** 13 December 2026 — project definition only in this repository.

[Acorn WAV to BASIC](https://github.com/bondandpollard/acorn-wav-to-basic) v0.2.0 has already implemented direct WAV-to-BASIC recovery in Python and JavaScript, with a [published browser visualiser](https://bondandpollard.github.io/acorn-wav-to-basic/web/). Its [technical documentation](https://github.com/bondandpollard/acorn-wav-to-basic/blob/main/VISUALISER.md) records the existing regression and acceptance evidence. Reuse the MIT-licensed engine and applicable tests as a foundation, but verify them again after integration into this repository. All implementation and acceptance tasks below refer to the consolidated converter unless explicitly stated otherwise.

The objective is to deliver a standalone client-side utility supporting all six conversion directions defined in [README.md](README.md). Develop from a small, verified implementation towards a complete system. Do not proceed from one conversion stage to the next until its acceptance criteria have been met, or any exceptions have been explicitly documented.

## Stage 0 — Requirements and reference data

- [x] Establish repository with a minimal BASIC fixture (`test/test.bas`).
- [x] Define initial scope, planned architecture and development sequence.
- [ ] Record applicable cassette, BBC BASIC token and UEF format references and supported subsets.
- [ ] Establish target machine/BASIC dialect and compatible cassette metadata defaults from known-good files.
- [ ] Establish independently verified fixtures for simple listings, quoted text, comments, encoded line references, multiple blocks and malformed input.
- [ ] Identify the original Asteroid and Star Wars recordings and matching recovered listings in the existing BBC BASIC archive.
- [ ] Set up the engine test harness and local static browser test environment.

## Stage 1 — WAV to BASIC

- [ ] Integrate and adapt the existing MIT-licensed JavaScript WAV reader, cassette decoder, block validation and BASIC detokeniser; separate reusable codec logic from visualisation-specific trace generation as appropriate.
- [ ] Port the applicable regression fixtures and reference comparison tests into this repository, retaining attribution and documenting any changes.
- [ ] Recover synthetic single-file recordings and validate the decoded bytes and listing.
- [ ] Compare the original Asteroid recording against the established Python decoder's binary and text results; verify all nine blocks, applicable CRCs and 2,236 tokenised bytes.
- [ ] Compare the original Star Wars recording against independently verified reference output.
- [ ] Reject damaged, incomplete and unsupported input without producing a misleading success result.
- [ ] Provide a minimal browser interface for local WAV input and BASIC output.

Acceptance: repeatable recovery of the agreed real recordings and synthetic fixtures, matching reference data; documented unsupported cases. The existing Python and JavaScript decoder results are reference evidence, not test results for the consolidated converter. Asteroid already passed a JavaScript/Python comparison in the separate project; Star Wars has developer-reported Python recovery results, but its independent JavaScript/Python comparison remains outstanding.

## Stage 2 — BASIC to WAV

- [ ] Implement BASIC tokenisation and cassette block assembly, including validated filename, addresses, sequence and integrity fields.
- [ ] Implement cassette frame/tone generation and PCM WAV output for the agreed profile.
- [ ] Start with the existing `10 PRINT "Hello world"` fixture, then test multi-line and multi-block programs.
- [ ] Decode generated WAV output with an independent reference decoder and compare tokenised data and source semantics.
- [ ] Load and run the generated recording on original Acorn hardware (initially the Acorn Electron, or another agreed compatible machine). Record machine, loading method, audio settings, fixture and observed result.
- [ ] Verify meaningful errors for invalid BASIC source and unsupported metadata or target profiles.

Acceptance: successful independent decoding and actual loading/running on original hardware. Emulator execution alone is not physical-hardware acceptance. If access to working hardware prevents this check, record it as outstanding rather than claiming success.

## Stage 3 — UEF to BASIC

- [ ] Implement a reader for the agreed UEF tape subset, including version, chunk lengths and supported data/timing representations.
- [ ] Extract supported cassette blocks via the shared representation and reuse the BASIC detokeniser.
- [ ] Compare known-good UEF files and their BASIC outputs with the established recovery workflow.
- [ ] Reject corrupt, truncated or unsupported images with meaningful diagnostics.

Acceptance: supported UEF fixtures produce the expected tokenised data and BASIC source without loss of program semantics.

## Stage 4 — BASIC to UEF

- [ ] Reuse the tokeniser and cassette block assembler to create supported UEF tape images.
- [ ] Load and run generated simple and multi-block BASIC programs in a compatible emulator.
- [ ] Verify metadata, block integrity and round-trip extraction with the reader and independent tooling where available.

Acceptance: generated UEF images are usable in the tested emulator and round-trip to the expected tokenised program and metadata.

## Stage 5 — WAV to UEF

- [ ] Reuse the WAV decoder and UEF writer without requiring BASIC detokenisation.
- [ ] Preserve supported cassette file data, block metadata and meaningful timing information.
- [ ] Compare converted real-recording images with the existing Acorn Tape Reader workflow at the logical cassette level.
- [ ] Load and run a converted supported BASIC program in a compatible emulator.

Acceptance: valid, emulator-compatible UEF output with no silent loss of supported cassette information.

## Stage 6 — UEF to WAV

- [ ] Reuse the UEF reader and WAV encoder, preserving supported tape information without interpreting the program payload.
- [ ] Verify generated audio with independent decoding and comparison of logical data and metadata.
- [ ] Load and run a supported generated recording on original Acorn hardware; record the result separately from emulator checks.
- [ ] Reject unsupported timing or chunk representations rather than producing an incorrectly simplified recording.

Acceptance: generated WAV represents the supported UEF tape contents and has passed the documented physical-hardware test.

## Stage 7 — Integration and release

- [ ] Complete the contextual conversion menu, metadata prompts, validation feedback and downloads for all six directions.
- [ ] Verify local processing, preservation of input files, correct output extensions, repeated conversions and responsive layout.
- [ ] Exercise complete workflows: WAV → BASIC → WAV; WAV → UEF → WAV; BASIC → UEF → BASIC; and equivalent cross-route comparisons.
- [ ] Verify failure paths, including unsupported formats, bad checksums, invalid source, malformed containers and unreasonable file sizes. Ensure conversion failure does not expose stale output as a new successful result.
- [ ] Run all engine and browser regression tests and record exact results and tested environments.
- [ ] Complete user guide, technical specification, supported format matrix, limitations and changelog.
- [ ] Confirm licensing of all distributed material; retain third-party attribution and avoid incompatible code reuse.
- [ ] Publish the accepted application on GitHub Pages and integrate with the Bond & Pollard website if appropriate.
- [ ] Verify actual deployed resource loading, conversion, download and mobile behaviour; record release version and tag.

## Deferred scope

Multiple cassette files, additional baud rates, other BASIC dialects and machine families, arbitrary binary files, full UEF chunk coverage, damaged-tape repair and advanced audio controls are candidates for later releases. They are not commitments for the initial implementation. The existing recovery utilities remain available throughout development.
