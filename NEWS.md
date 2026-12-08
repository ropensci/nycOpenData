# nycOpenData 0.2.4

## Bug fixes and reliability improvements

- Updated the getting-started vignette to use a locally stored data snapshot, eliminating its dependence on live API requests during package builds and checks.
- Updated API-related tests to use recorded HTTP responses and mocked catalog data, reducing reliance on external services.
- Configured HTTP test cassettes to use replay-only mode, preventing unintended live API requests during testing.
- Improved input validation in `nyc_pull_dataset()` so invalid arguments are rejected before retrieving the live dataset catalog.
- Improved handling of network connection failures and unavailable API services.
- Added regression tests for HTTP 503 responses, network connection failures, and infinite timeout values.
- Moved `curl` from Imports to Suggests.
- Verified that package tests and vignette builds can complete without an internet connection.
- Updated the minimum supported R version to 4.1.0 to reflect the use of native R pipe syntax.

# nycOpenData 0.2.3

## rOpenSci release

- Accepted into the rOpenSci software ecosystem following open peer review.
- Addressed reviewer feedback throughout the package.
- Expanded documentation and examples.
- Added and improved automated tests.
- Improved internal code quality and package infrastructure.
