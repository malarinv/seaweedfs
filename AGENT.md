# Agent Instructions — seaweedfs-fork

This repository is a **fork** of seaweedfs kept in sync by forklift. Everything between the two markers below is generated from `.forklift/registry.yaml`: edit the registry and re-run `forklift render` rather than editing the block. Prose outside the markers is hand-maintained and preserved byte-for-byte.

<!-- GENERATED:FORKLIFT_START -->
<!-- Do not edit this block: `forklift render` regenerates it. The tables come from .forklift/registry.yaml; the situation playbook comes from templates/situations.yaml. -->
## Fork Identity & Remotes
- **Fork remote/branch**: `origin/feat/local-remote-storage`
- **Upstream remote/branch**: `upstream/master`
- **Expected fork commits**: `14`

## Fork-Owned Features
These are the paths this fork owns; prefer ours when they conflict with upstream, and register any new fork-owned path in `.forklift/registry.yaml` before relying on it.

| Feature | Description | Owned Paths |
| --- | --- | --- |
| local remote storage backend | Read-only local filesystem RemoteStorageClient for cache-on-read migrations: serves a host directory tree as a remote storage target so reads of a SeaweedFS FUSE mount pull from the legacy path and then live in the chunk cache. Used by the arr-system migration to read a legacy HDD without copying it into SeaweedFS first. | `weed/remote_storage/local/`<br>`weed/pb/remote.proto`<br>`weed/pb/remote_pb/`<br>`weed/shell/command_remote_configure.go`<br>`weed/command/imports.go` |
| fork container build | Multi-arch dev container workflow for the fork's feature branch, publishing ghcr.io/malarinv/seaweedfs:feat-local-remote-storage-{amd64,arm64,multi}. | `.github/workflows/container_local_remote.yml` |

## Verification Commands
- **Typecheck**: `go vet ./weed/...`
- **Test**: `go test ./weed/...`
- **Lint**: `gofmt -l weed/`

## Divergences & Intentional Removals
**Divergences (upstream-owned, take upstream):**

None registered.

**Intentional removals (deleted on purpose):**

None registered.

## Fork Maintenance Situations
The person asking for work on this fork describes **what they want**, not how the harness works. Match their request to a situation below, read that procedure, and follow it. Never ask them which command to run, which registry field to fill, or which files a feature owns — that is the procedure's work, not theirs.

| They say something like | What you do | Where the procedure is |
| --- | --- | --- |
| "set this fork up", "make this repo fork-aware", "we are forking this project" | draft the registry, install the harness, and hand back the worklist of what still needs claiming | the `forklift-init` skill |
| "I just added a feature", "make sure my new code survives the next sync" | register the feature so the next rebase cannot drop it | the `forklift-maintain` skill, § *Register a feature* |
| "sync with upstream", "pull in upstream's changes", "rebase onto upstream" | size the conflict surface, rebase, resolve, gate, and push | the `sync-upstream` skill |
| "is the fork healthy", "what drifted", "does the registration still match the code" | audit the registration against the tree and report the findings | the `forklift-doctor` skill |
| "the rebase went wrong", "features got dropped", "the history is too tangled to rebase" | triage the history and rebuild it topically | the `forklift-maintain` skill, § *Rebuilding the history* |
<!-- GENERATED:FORKLIFT_END -->

## Repository Specific Notes

