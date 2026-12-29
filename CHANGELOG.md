# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Change

- Require Ruby 3.3 or later: Ruby 3.2 has reached its end of life.
- Test on Ruby 4.1.

## [1.2.2] - 2026-12-28

### Fix

- Require `pdf-reader` 2.18 or later, which fixes denial of service vulnerabilities triggered by malicious PDFs:
  - fixed in 2.17: GHSA-5pv3-cj7j-2x53 (CVE-2026-155159), GHSA-422v-w96h-7fwf (CVE-2026-155652), GHSA-3hcv-pcvp-4p4v (CVE-2026-155650), GHSA-cfvq-g9f3-26jg (CVE-2026-155651), GHSA-j68v-w98v-5pqv (CVE-2026-155649), GHSA-4f58-q683-746g (CVE-2026-155158) and GHSA-rch6-9fhj-fjp3;
  - fixed in 2.18: GHSA-ch63-h7wf-rxf2 (CVE-2026-159134), GHSA-8pfq-4m37-x9h7 and GHSA-gw54-prvv-3882.

## [1.2.1] - 2026-10-09

### Add

- Test the lowest supported dependency versions (`nokogiri` 1.13.0, `pdf-reader` 2.16.0) in CI.

### Fix

- Bound `nokogiri` below 2 so a future major release cannot be installed unseen.

## [1.2.0] - 2026-09-14

### Add

- Add optional official Schematron validation through the lightweight `facturx-schematron` companion gem.
- Add Schematron issues and strict errors to the existing validation model for all writing and attachment workflows.
- Add shared bounded subprocess execution for Ghostscript and SaxonC without loading optional rules in the core gem.

### Fix

- Preserve non-UTF-8 invoice text when passing parsed XML to SaxonC.
- Report oversized Schematron output as a resource limit instead of malformed validation output.
- Keep subprocess timeout diagnostics valid UTF-8 while preserving raw successful output bytes.

## [1.1.0] - 2026-09-14

### Add

- Add packaged reference documentation for the public API and operational constraints.
- Add structured XML and document validation reports with a shared issue model.
- Add precise errors for invalid input sources, invalid documents, and unavailable schemas.

### Fix

- Validate generated XML only once before composing and verifying the PDF.
- Limit the supported public surface to facades, domain values, results, profiles, and emitted errors.
- Keep profile metadata independent from the bundled schema layout.
- Expose strict XML failures from `attach` through the shared validation report and issue model.

### Del

- Remove `verify_xml`, `Conformance` reports, `ConformanceError`, and direct access to implementation services.
- Remove `Profile#xsd_path` and the public schema layout constants from `Profiles`.
- Make the internal `Profiles` lookup constants private; use `Profiles.all`, `.fetch`, or `.for_guideline_urn`.

## [1.0.0] - 2026-09-13

### Add

- Add immutable invoice construction through a typed nested DSL.
- Add aggregated document conformance validation for all five built-in profiles.
- Add profile-specific Factur-X XML generation and PDF generation from typed documents.
- Add strict RBI signatures for the public models, builders, reports, errors, and facades.
- Add maintainer verification of term membership and cardinalities against pinned official workbooks.

### Fix

- Fix partial or unrepresentable values so supplied data is rejected instead of silently discarded.
- Fix repeated credit transfers and discriminated references across semantic round trips.
- Fix MINIMUM accounting-currency tax totals without emitting the forbidden tax currency term.
- Fix invalid profile objects to raise the documented typed error.

## [0.2.0] - 2026-09-12

### Add

- Read XML or PDF bytes into an immutable, typed EN16931 document model with structured diagnostics.
- Map the complete EN16931 semantic term set and the MINIMUM, BASIC WL, and BASIC subsets.
- Verify semantic mapping provenance and official examples with the maintainer reference task.

## [0.1.0] - 2026-09-11

### Add

- Validate Factur-X 1.09.2 XML against its profile XSD.
- Compose PDF/A-3b Factur-X documents with Ghostscript.
- Extract embedded Factur-X XML from PDF documents.

[Unreleased]: https://github.com/AdVitam/facturx/compare/v1.2.2...HEAD
[1.2.2]: https://github.com/AdVitam/facturx/compare/v1.2.1...v1.2.2
[1.2.1]: https://github.com/AdVitam/facturx/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/AdVitam/facturx/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/AdVitam/facturx/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/AdVitam/facturx/compare/v0.2.0...v1.0.0
[0.2.0]: https://github.com/AdVitam/facturx/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/AdVitam/facturx/releases/tag/v0.1.0
