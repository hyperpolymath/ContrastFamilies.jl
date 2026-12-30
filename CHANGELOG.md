<!-- SPDX-License-Identifier: MPL-2.0 -->
# Changelog

All notable changes to ContrastFamilies.jl are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and
versions follow semantic versioning once a version is tagged.

## [Unreleased]

### Added

- This changelog and a `docs/` directory (overview, API summary, grammar and
  refusals), written from the README and the exported API. Documentation
  only: no code or API change, so the version stays at 0.1.0.

### Changed

- `Project.toml` now carries a `description` and `license = "MPL-2.0"`, and a
  `[compat]` bound for the test extra `Test` as well as for `SHA` and
  `julia`, matching the ExactCounts.jl pilot template. Metadata only: no API
  change, so the version stays at 0.1.0 rather than taking a minor bump.

## [0.1.0] - untagged

The current `Project.toml` version, set in commit history as "0.1.0
(untagged)". No git tag or GitHub release exists yet.

### Added

- R-style model-formula parsing against a caller-supplied column whitelist
  (`parse_formula`), with a closed lexer character set: quotes, backticks,
  `;`, `$`, `=`, `%`, brackets and non-ASCII characters are rejected, the
  only function call in the grammar is `I(...)` with arithmetic inside, and
  R reserved words and `..N` are refused even if whitelisted.
- Term expansion and canonical form (`expand_terms`, `canonical`,
  `to_string` round-trips to an equal tree), a provenance hash of the
  formula as written and an equivalence key for its canonical form.
- Contrast derivation (`contrasts`: `:treatment` against an explicit
  reference, `:pairwise`), Benjamini-Hochberg family sizing (`bh_family`,
  overflow-checked), `assert_family_size` refusal on a mismatched p-value
  vector, and Markdown/JSON derivation reports.
- Explicit refusals: random effects, `.`, `^` and `/` outside `I()`, and
  `%in%` raise `UnsupportedInV1` rather than being silently dropped.
- CI on Julia 1.10 and 1.12, plus an R-oracle job
  (`CONTRASTFAMILIES_R_ORACLE=1`) comparing formulas against R's `terms()`
  and contrast counts against `contr.treatment` and `combn`.

### Not yet present

- Machine-checked (Agda) proofs of the counting and canonical-form lemmas
  are planned and are not in this repository; the injection boundary is
  enforced by construction and checked by the test suite's injection
  corpus, not formally proved about the Julia code.
