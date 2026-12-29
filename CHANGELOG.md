# Change Log
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [1.1.1] - 2026-12-29

### Added
- Ruby 4.1 in the CI test matrix. No code changes.

## [1.1.0] - 2026-11-03

### Changed
- Uses cinebase 5.9: performances take the raw `title:`, so audience labels become variants, and series prefixes such as `Met Opera:` become the performance's `event`.

### Fixed
- `THE DEVILS (4K Restoration)` reads "The Devils", not "The Devils (4K".

## [1.0.1] - 2026-11-02

### Changed
- Requests and London times use cinebase 5.8's `Cinebase::Http` and `Cinebase::London`.
- HTTP errors read "HTTP error 500 from riocinema.org.uk" instead of "Rio Cinema HTTP error 500".

### Removed
- `RioUk::Performance::TIME_ZONE`, now unused.

## [1.0.0] - 2026-11-02

The first release, as 1.0.0.

### Added
- `RioUk::Cinema.all` and `RioUk::Cinema.new(id)` for the Rio Cinema in Dalston, London, keyed `rio`, with its address from the website's footer and coordinates from OpenStreetMap.
- `RioUk::Performance.at(id, from:, to:)`, from the Savoy Systems programme embedded in the what's on page, which holds every advertised date in one request. Sold out performances are included without a booking link. Gigs and parties are left out.
- Variants from the Rio's performance flags and titles, film years from the listing, and title clean-up for strands, presenters, directors, extras and capitals.
- A fixture trimmed from a live page, a live shape test that checks real responses without storing them, and GitHub Actions CI and release workflows.
