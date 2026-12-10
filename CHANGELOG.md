# Changelog

All notable changes to this project are documented here. Releases are cut by
pushing a `vX.Y.Z` tag; the release workflow publishes the matching section.

## [Unreleased]

- Added: `ans_adcs` role, `site.yml` and `playbook_root_crl.yml`: a two-tier ML-DSA AD CS PKI with an offline
  standalone root (ML-DSA-87), powered on and off through Proxmox, and an enterprise subordinate (ML-DSA-65) that
  serves the CRLs and CA certificates from IIS.
- Added: Shared files from `ans-template`.
