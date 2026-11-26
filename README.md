# Scoop bucket for KubeMemLens

[![Tests](https://github.com/danushkastanley/scoop-bucket/actions/workflows/ci.yml/badge.svg)](https://github.com/danushkastanley/scoop-bucket/actions/workflows/ci.yml) [![Install test](https://github.com/danushkastanley/scoop-bucket/actions/workflows/install-test.yml/badge.svg)](https://github.com/danushkastanley/scoop-bucket/actions/workflows/install-test.yml) [![Excavator](https://github.com/danushkastanley/scoop-bucket/actions/workflows/excavator.yml/badge.svg)](https://github.com/danushkastanley/scoop-bucket/actions/workflows/excavator.yml)

A [Scoop](https://scoop.sh) bucket for the `kubectl memlens` plugin from
[KubeMemLens](https://github.com/danushkastanley/KubeMemLens). The plugin
explains why Pod memory is high, using cgroup v2 evidence.

## Install

```pwsh
scoop bucket add kubememlens https://github.com/danushkastanley/scoop-bucket
scoop install kubememlens/kubectl-memlens
kubectl memlens version
```

Scoop puts `kubectl-memlens.exe` on your `PATH`, which is how `kubectl` finds
the plugin. Windows on amd64 and arm64 are supported.

Full cgroup detail needs the KubeMemLens Helm chart in the cluster; see the
[installation guide](https://github.com/danushkastanley/KubeMemLens/blob/main/docs/installation.md).
Without the chart the plugin shows Metrics API working set only, which needs
metrics-server.

## Update and remove

```pwsh
scoop update kubectl-memlens
scoop uninstall kubectl-memlens
```

## How the manifest stays current

The manifest points at the Windows archives of a KubeMemLens GitHub release and
pins their SHA-256 hashes. Scoop checks the hash of what it downloads before it
installs.

The `Excavator` workflow runs every four hours. When KubeMemLens publishes a new
stable release it rewrites the manifest: the version, the two archive addresses,
and the hashes, which it reads from that release's `checksums.txt`. It uses only
this repository's own workflow token.

The `Install test` workflow installs the plugin on a Windows runner from the
manifest in this repository and checks that it reports the manifest's version.
It also runs the update with the current version and fails if the result
differs from the committed manifest, so a change to the release's file names or
checksum list is caught here.

Scoop verifies the archive hash only. To check the release signature and
provenance as well, follow the verification steps in the
[KubeMemLens README](https://github.com/danushkastanley/KubeMemLens/blob/main/README.md).

## Report a problem

For a wrong hash or a failed install, open an issue in this repository. For
anything about the plugin itself, use the
[KubeMemLens issues](https://github.com/danushkastanley/KubeMemLens/issues).
