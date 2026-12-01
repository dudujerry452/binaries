# binaries

Release assets used as `fetchurl` sources by Nix builds.

- Assets are **content-addressed**: the filename is the SHA-256 of the file.
- Nothing here is a source mirror; each file is pinned by hash in the consuming Nix
  expression, so re-uploading a different file under the same name has no effect.
- No source code, no build scripts.
