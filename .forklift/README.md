# SeaweedFS fork sync log

Fork: `malarinv/seaweedfs` (origin) of `seaweedfs/seaweedfs` (upstream, `master`).
Working branch: `feat/local-remote-storage`.

The fork carries the `local` remote-storage backend (read-only host filesystem
target for cache-on-read migrations) plus a dedicated container workflow. See
`registry.yaml` for the owned paths and `SKILL.md` for the sync procedure.

## Sync points

Record each rebase onto upstream here: upstream commit, fork tip, conflicts
resolved, and validation run.

| Date | Upstream base | Fork tip | Notes |
|------|---------------|----------|-------|
| 2026-12-14 | `574c4c84b` | `ae233ff10` | Rebased in PR #1 (rebase/local-remote-storage-on-upstream). Conflicts: `remote.proto` (local_path 80 -> 90), `remote.pb.go` (regenerated), `command_remote_configure.go` (upstream `configureFlagSet` + `local.path`), `docker/Dockerfile.go_build` (took upstream). API adaptation: `UpdateFileMetadata` now returns `(*filer_pb.RemoteEntry, error)`. Validated `go build ./weed` + `go test ./weed/remote_storage/local/`. |
