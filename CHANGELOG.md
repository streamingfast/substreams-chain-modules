# Changelog

## Unreleased

### Changed

- Rename every `<name>-substreams` package to the organization-scoped `sf/<name>` (e.g. `uniswap-v4-substreams` → `sf/uniswap-v4`), along with its folder (`dex/uniswap-v4`) and Cargo crate (`uniswap_v4`). Packed files are now named `sf-<name>-<version>.spkg`. Declaring a scoped `package.name` requires a Substreams CLI release newer than v1.27.0.
