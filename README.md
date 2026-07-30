# Fictor releases

This repository is the public, binary-only distribution channel for Fictor.
Fictor's product source is proprietary and is not hosted here.

Official product information and installation guidance: <https://fictor.dev/>

Each GitHub Release contains platform archives and a `SHA256SUMS` file. That file
lists every platform archive. Download it and the archive for your platform,
then select the matching line. For example, on Linux amd64:

```sh
grep 'fictor_v0.1.0-alpha.3_linux_amd64.tar.gz$' SHA256SUMS | sha256sum -c -
```

The release archive includes the Fictor Alpha Evaluation Licence, privacy and
security notices, a CycloneDX SBOM, and third-party licence texts. Read those
documents before using the software.

Security reports: <security@fictor.dev>
