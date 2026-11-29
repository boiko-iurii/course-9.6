# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.2.0] - 2026-11-29

### Added

- Find notes by tag, or by any text in their title or body (case-insensitive)
- Export a whole notebook to a JSON string without writing a file

### Fixed

- Duplicate tags on a note can be cleaned up, keeping their original order
- Loading a notes file that does not exist can fall back to an empty notebook instead of failing

## [0.1.0] - 2026-01-15

### Added

- Initial release of the `notes` library
- In-memory notebook with add / get / list / remove / find
- JSON persistence via `storage.save` and `storage.load`
