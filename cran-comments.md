## Resubmission following archival

This submission of nycOpenData (version 0.2.4) addresses the issues related to the use of external internet resources during package checks that resulted in the package being archived.

The following changes have been implemented:

- All live API requests in the getting-started vignette are now unevaluated during package builds and checks.
- A locally stored data snapshot is used for reproducible examples and visualizations in the vignette.
- API-related tests use recorded HTTP responses and mocked catalog data.
- HTTP test cassettes are configured in replay-only mode to prevent unintended live network requests.
- Input validation is performed before retrieving the live dataset catalog.
- Network connection failures and HTTP errors are handled with informative error messages.
- Regression tests have been added for HTTP 503 responses, network connection failures, and infinite timeout values.

The complete test suite and vignette build have been successfully executed with the internet connection disabled.

I apologize for missing the previous CRAN correspondence and appreciate your time in reviewing this resubmission.

## Test environments

- Local macOS (Apple Silicon), R 4.6.2

## R CMD check results

0 errors | 0 warnings | 0 notes

All 104 test assertions passed, with no failures, warnings, or skips.

## Offline verification

- Complete test suite: passed (104 assertions)
- Vignette build: passed

Package tests and vignette builds no longer require access to the live NYC Open Data API.
