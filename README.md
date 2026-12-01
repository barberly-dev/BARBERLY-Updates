# BARBERLY Updates

This repository is the official public update channel for the BARBERLY Android applications.

- `barber.json` — update manifest for `com.barberly.barberly_barber`
- `customer.json` — update manifest for `com.barberly.barberly_customer`

Both manifests are initially disabled. They must remain disabled until production APKs are built with the established signing key, their package identities and SHA-256 checksums are verified, and compatibility with the previously installed apps is confirmed.

Public release assets are published through the protected release workflow in `barberly-dev/Barberly`. Never upload secrets, signing keys, or service-account files here.
