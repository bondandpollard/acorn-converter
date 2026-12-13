# Acorn Converter

A planned self-contained browser utility for converting Acorn cassette recordings, Unified Emulator Format (UEF) tape images and BBC BASIC source listings.

**Status:** Project definition — 13 December 2026. No conversion engine or browser application has yet been implemented in this repository. The existing `test/test.bas` is a simple starting fixture.

## Licence

Copyright (c) 2026 Bond & Pollard Ltd.

Released under the MIT Licence. See [LICENSE](LICENSE). This licence applies to original project code and documentation, not to third-party software or the contents of tapes and files supplied to the converter.

## 1. Purpose

The objective is to simplify the recovery, preservation, modification and reuse of software originally written for the BBC Micro and Acorn Electron. A user should be able to recover a cassette recording, inspect or amend its BASIC source, run the program in an emulator and ultimately transfer it back to original hardware using a generated WAV recording.

The project consolidates workflows currently performed with separate utilities. Existing repositories and their established recovery procedures will remain available and unchanged.

The first conversion direction is already available as a separate project: [Acorn WAV to BASIC](https://github.com/bondandpollard/acorn-wav-to-basic) v0.2.0 provides a Python reference decoder and an independently tested JavaScript browser decoder with an interactive visualiser. [Run From Sound to Software online](https://bondandpollard.github.io/acorn-wav-to-basic/web/). The existing MIT-licensed decoder provides a working foundation for this project; integration and acceptance in this repository remain outstanding.

## 2. Functional requirements

### 2.1 Conversion operations

| Input | Output | Purpose | Status |
| --- | --- | --- | --- |
| WAV | BASIC | Recover a tokenised BASIC program as a readable listing directly from cassette audio. | Planned |
| BASIC | WAV | Tokenise a BASIC listing and encode it as cassette audio for loading on original hardware. | Planned |
| UEF | BASIC | Extract and detokenise a BASIC program from a supported UEF tape image. | Planned |
| BASIC | UEF | Tokenise a listing and create a compatible UEF tape image. | Planned |
| WAV | UEF | Recover cassette blocks and create an emulator-compatible tape image. | Planned |
| UEF | WAV | Encode supported tape data and timing information as cassette audio. | Planned |

The initial release targets one complete, standard 1200-baud BBC BASIC cassette file per conversion. Support for multiple files, alternative baud rates, machine-code files, other Acorn formats and damaged recordings is outside the initial acceptance scope. WAV/UEF conversion should preserve supported cassette data and metadata without requiring detokenisation; it must reject unsupported content rather than silently discard it.

### 2.2 User interface

- Select an input format or identify it from the selected file; validate the contents rather than relying solely on the extension.
- Present the two applicable output formats in a contextual conversion menu.
- Select a local file and display its filename, conversion diagnostics and available metadata.
- For BASIC input, accept plain-text, line-numbered source; allow a recovered listing to be viewed and downloaded for external editing.
- Where a new cassette image is generated from BASIC, prompt for the cassette filename and appropriate load/execution metadata; validate the selected target profile.
- Start conversion explicitly, report success or a meaningful error and offer the resulting file for download only after validation.
- Preserve the source file. The browser manages destination selection and duplicate filenames.
- Do not transmit files, audio or program text to a server. No accounts, external APIs, runtime libraries or installation should be required for normal use. The application should run from a static website, and locally subject to browser file-access policies.

### 2.3 Integrity and compatibility

- Validate WAV encoding, supported UEF version/chunk types, cassette framing, block sequence, file identity, metadata, final-block markers and applicable checksums.
- Support the initial PCM WAV input profile used by the existing Python decoder: mono or stereo (first channel initially), 8-bit or 16-bit PCM, sample rates of at least 22,050 Hz. These are target requirements for the consolidated converter, not verified capabilities of this repository. The separate WAV-to-BASIC browser decoder supports 22,050–192,000 Hz PCM within its documented size limits.
- Implement the appropriate classic BBC BASIC token table, line record format and encoded line references. Preserve program meaning, including quoted strings, comments and line references. Reject unsupported constructs and dialects explicitly.
- Establish the initial cassette filename, address, block and audio timing conventions against known-good recordings and reference implementations before encoding. Do not assume that all BASIC dialects or machine models share identical conventions.
- Use a documented supported UEF subset, including required tape data and timing chunks. Handle compression only if explicitly supported and tested; reject unsupported chunks or representations that would affect fidelity.
- Do not confuse byte-for-byte tokenised program equivalence with source formatting equivalence, or logical cassette equivalence with identical audio samples. Newly generated WAV files need not reproduce the original analogue waveform.
- Reject incomplete or corrupt input with a diagnostic and no misleading successful output. Audio restoration and forensic recovery are separate workstreams.

## 3. Proposed technical architecture

Keep the mathematical and format-processing engine independent of the browser interface. Develop and test each conversion incrementally rather than writing six independent converters.

```text
WAV input  <--> WAV codec   <---+
                                |
UEF input  <--> UEF codec   <---> Common cassette representation
                                |  (files, blocks, metadata, timing)
BASIC text <--> BASIC codec <--+
```

The BASIC codec converts between source text and tokenised program bytes; cassette assembly/disassembly converts those bytes into or out of the common cassette representation. The WAV codec handles PCM samples, tone/frame encoding and decoding; the UEF codec reads and writes the supported tape container. The shared cassette layer manages block headers, payload, sequence, timing and integrity checks. Preserve supported metadata throughout and make any representation limitations explicit.

The proposed runtime is ordinary HTML, CSS and JavaScript, using browser file and download facilities. Node.js may be used for engine regression tests and browser automation for acceptance tests; they are development dependencies only. No particular implementation or toolchain is committed by this specification.

## 4. Repository structure

The repository currently contains `test/test.bas`. The following is the intended layout as development proceeds; it does not describe files already implemented.

```text
acorn-converter/
├── README.md
├── ROADMAP.md
├── CHANGELOG.md
├── LICENSE
├── .gitignore
├── BASIC/                   # Local working BASIC files
├── UEF/                     # Local working tape images
├── WAV/                     # Local working recordings
├── web/
│   ├── index.html
│   ├── css/converter.css
│   └── js/
│       ├── converter.js     # User interface and orchestration
│       ├── cassette.js      # Shared cassette data and validation
│       ├── basic.js         # BASIC tokenisation/detokenisation
│       ├── uef.js           # UEF container handling
│       └── wav.js           # PCM and cassette audio processing
├── test/                    # Fixtures and regression tests
│   └── test.bas             # Existing minimal BASIC fixture
└── documents/               # Technical specification and user guide
```

Keep personal working recordings and generated conversion outputs out of Git. Store deliberately selected, redistributable fixtures in `test/`. Avoid duplicating historical archives: link to the established source repository and use optional local paths for large real-recording tests.

## 5. Development and acceptance

Follow [ROADMAP.md](ROADMAP.md), using a working, testable implementation at each stage (Gall's Law). The first target is to integrate and adapt the existing JavaScript WAV decoder, cassette validation and BASIC detokeniser from Acorn WAV to BASIC, keeping the engine separate from the user interface. Re-run the applicable regression tests in this repository and compare recovered binary and text against the existing Python reference decoder. The next target is BASIC-to-WAV, with physical Acorn Electron or BBC Micro acceptance before expanding the remaining routes.

Each stage must have documented input/output formats, repeatable regression tests, negative tests and acceptance evidence. Emulator tests and original-hardware tests must be recorded separately. No conversion or compatibility claims are made until supported by results. Release history is recorded in [CHANGELOG.md](CHANGELOG.md).

## 6. Related projects

- [BBC BASIC archive](https://github.com/bondandpollard/bbc-basic) — original programs and recordings.
- [Acorn software recovery and preservation](https://github.com/bondandpollard/bbc-basic/blob/main/RECOVERY.md) — established recovery workflow.
- [Acorn WAV to BASIC](https://github.com/bondandpollard/acorn-wav-to-basic) — existing MIT-licensed Python reference decoder, JavaScript browser decoder and interactive cassette visualiser. [Run online](https://bondandpollard.github.io/acorn-wav-to-basic/web/) · [Technical documentation](https://github.com/bondandpollard/acorn-wav-to-basic/blob/main/VISUALISER.md).
- [Acorn WAV to UEF](https://github.com/bondandpollard/acorn-wav-to-uef) — working installation of the GPLv3 Acorn Tape Reader and recovery guide.
- [Acorn Tape Reader](https://github.com/bondandpollard/acorn-tape-reader) — Dominic Ford's GPLv3 utility.
- [Acorn UEF to WAV](https://github.com/bondandpollard/acorn-uef-to-wav) — FreeUEF, a third-party utility by Thomas Harte.

Use published format specifications and independently developed implementations for the new MIT project. Existing GPL code and third-party binaries must not be copied into it under MIT terms. Reference outputs can be compared using material that may lawfully be used for testing. Preserve original copyright and licence notices where applicable.
