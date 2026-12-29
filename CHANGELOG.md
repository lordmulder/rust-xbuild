# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## 1.101-trixie-r1

### Changed

- Rust base image updated to version `1.101.0` (2026-12-29).

## 1.100-trixie-r3

### Changed

- Rust base image updated to version `1.100.1` (2026-12-19).

## 1.100-trixie-r2

### Changed

- Rust base image updated to version `1.100.0` (2026-11-17).

## 1.100-trixie-r1

### Changed

- Rust base image updated to version `1.100.0` (2026-11-12).

## 1.99-trixie-r1

### Changed

- Rust base image updated to version `1.99.0` (2026-10-02).
- Updated LLVM linker-tools to version `23.1.2-1` (2026-09-22).

## 1.98-trixie-r6

### Changed

- Rust base image updated to version `1.98.1` (2026-09-26).

## 1.98-trixie-r5

### Changed

- Rust base image updated to version `1.98.1` (2026-09-19).

## 1.98-trixie-r4

### Changed

- Rust base image updated to version `1.98.1` (2026-09-09).

## 1.98-trixie-r3

### Changed

- Rust base image updated to version `1.98.0` (2026-08-28).

## 1.98-trixie-r2

### Changed

- Rust base image updated to version `1.98.0` (2026-08-25).

## 1.98-trixie-r1

### Changed

- Rust base image updated to version `1.98.0` (2026-08-20).

## 1.97-trixie-r3

### Changed

- Rust base image updated to version `1.97.1` (2026-08-05).

## 1.97-trixie-r2

### Changed

- Rust base image updated to version `1.97.1` (2026-07-16).

## 1.97-trixie-r1

### Changed

- Rust base image updated to version `1.97.0` (2026-07-09).

## 1.96-trixie-r3

### Changed

- Rust base image updated to version `1.96.1` (2026-07-01).

## 1.96-trixie-r2

### Changed

- Rust base image updated to version `1.96.0` (2026-06-14).

## 1.96-trixie-r1

### Changed

- Rust base image updated to version `1.96.0` (2026-05-29).
- Updated LLVM linker-tools to version `22.1.6-1` (2026-05-19).

## 1.95-trixie-r8

### Changed

- Rust base image updated to version `1.95.0` (2026-05-23).

## 1.95-trixie-r7

### Changed

- Rust base image updated to version `1.95.0` (2026-05-20).

## 1.95-trixie-r6

### Changed

- Rust base image updated to version `1.95.0` (2026-05-11).

## 1.95-trixie-r5

### Changed

- Rust base image updated to version `1.95.0` (2026-05-09).

## 1.95-trixie-r4

### Changed

- Rust base image updated to version `1.95.0` (2026-04-24).

## 1.95-trixie-r3

### Changed

- Rust base image updated to version `1.95.0` (2026-04-22).

## 1.95-trixie-r2

### Changed

- Rust base image updated to version `1.95.0` (2026-04-18).
- Updated LLVM linker-tools to version `22.1.3-1` (2026-04-09).

## 1.95-trixie-r1

### Changed

- Rust base image updated to version `1.95.0` (2026-04-17).

## 1.94-trixie-r4

### Added

- Added the `pandoc` package to the Docker image.

## 1.94-trixie-r3

### Changed

- Rust base image updated to version `1.94.1` (2026-03-27).

## 1.94-trixie-r2

### Changed

- Rust base image updated to version `1.94.0` (2026-03-20).

## 1.94-trixie-r1

### Added

- Link "our" static musl libraries to the Rust `self-contained` directory.

### Changed

- Rust base image updated to version `1.94.0` (2026-03-05).

## 1.93-trixie-r7

### Changed

- Rust base image updated to version `1.93.1` (2026-02-27).

## 1.93-trixie-r6

### Changed

- Rust base image updated to version `1.93.1` (2026-02-25).

## 1.93-trixie-r5

### Changed

- Rust base image updated to version `1.93.1` (2026-02-13).

## 1.93-trixie-r4

### Changed

- Some improvements to how `appimagetool` is added to the image.

## 1.93-trixie-r3

### Changed

- Rust base image updated to version `1.93.0` (2026-02-05).

### Added

- Added `appimagetool` to the image, for easy generation of AppImage files.

### Removed

- Removed the `fpm` tool and `ruby-dev` from the image.

## 1.93-trixie-r2

### Changed

- Rust base image updated to version `1.93.0` (2026-02-03).

### Added

- Included `cargo-edit` tool into the image.

## 1.93-trixie-r1

### Changed

- Rust base image updated to version `1.93.0` (2026-01-22).

## 1.92-trixie-r5

### Changed

- Rust base image updated to version `1.92.0` (2026-01-01).

## 1.92-trixie-r4

### Added

- Build `musl-gcc` for all supported platforms (except for `powerpc64le`)

## 1.92-trixie-r3

### Changed

- Rust base image updated to version `1.92.0` (2025-12-14).

## 1.92-trixie-r2

### Fixed

- Re-added the missing `make` executable to the image.

## 1.92-trixie-r1

### Changed

- Rust base image updated to version `1.92.0`

### Removed

- Dropped 'i686' support FreeBSD, because FreeBSD 15.0 no longer supports it.
