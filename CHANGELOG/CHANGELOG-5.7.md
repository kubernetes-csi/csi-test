# Release notes for v5.7.0

# Changelog since v5.6.0

## Changes by Kind

### Feature

- Add sanity tests for `ControllerGetNodeInfo` and update container-storage-interface/spec to v1.14.0. ([#635](https://github.com/kubernetes-csi/csi-test/pull/635), [@torredil](https://github.com/torredil))

### Bug or Regression

- Fix the CreateSnapshot topology sanity test, which failed for drivers that return the snapshot accessible topology, and make it check what the CSI spec requires. ([#644](https://github.com/kubernetes-csi/csi-test/pull/644), [@mnencia](https://github.com/mnencia))
- Fix the ListVolumes sanity test so that it no longer fails when other volumes are created or deleted concurrently. ([#619](https://github.com/kubernetes-csi/csi-test/pull/619), [@dlanov](https://github.com/dlanov))

## Dependencies
- since commit 95f23ec4c31084827d2f6744290a06ef844d657a

### Added
_Nothing has changed._

### Changed
- github.com/container-storage-interface/spec: [v1.13.0 → v1.14.0](https://github.com/container-storage-interface/spec/compare/v1.13.0...v1.14.0)
- github.com/onsi/ginkgo/v2: [v2.32.1 → v2.34.0](https://github.com/onsi/ginkgo/compare/v2.32.1...v2.34.0)
- github.com/onsi/gomega: [v1.42.1 → v1.45.0](https://github.com/onsi/gomega/compare/v1.42.1...v1.45.0)
- google.golang.org/grpc: [v1.83.1 → v1.86.0](https://github.com/grpc/grpc-go/compare/v1.83.1...v1.86.0)

### Removed
_Nothing has changed._
