# README 

[![License: CC BY 4.0](https://img.shields.io/badge/license-CC--BY--4.0-blue)](LICENSE)

This is the addendum for the tesseract paper. 

## Releasing

1. Update `CHANGELOG.md`: move the `[Unreleased]` entries under a new `## [X.Y.Z] - YYYY-MM-DD` heading.
2. Tag the release commit `vX.Y.Z` and push the tag (`git tag vX.Y.Z && git push origin vX.Y.Z`).
3. The Release workflow publishes a GitHub Release with that changelog section as its notes. It fails if the section is missing.

## License

The paper text is licensed under [CC BY 4.0](LICENSE) (Creative Commons Attribution 4.0 International).
