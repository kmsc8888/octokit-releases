# OctoKit Releases & Update Metadata

This repository hosts **compiled release assets, checksums, and signed update manifests only**.
Source code is intentionally excluded from this repository.

## Contents
- `channels/stable/x64/manifest.json` — Signed RSA-2048 TUF-style release update metadata
- `engines/engines.manifest.json` — Pinned external engine catalog & verification rules
- `checksums/v1.0.0-SHA256SUMS.txt` — SHA-256 verification checksums for release packages
- `octokit-release-public.xml` — Public verification key for manifest signatures

## Binary Releases
Download installers and portable packages from **GitHub Releases** (`v1.0.0`):
- `OctoKit-1.0.0-x64.msi` (Windows x64 MSI installer, ConfuserEx-protected core binaries)
- `OctoKit-1.0.0-win-x64.zip` (Windows x64 portable package, ConfuserEx-protected core binaries)
