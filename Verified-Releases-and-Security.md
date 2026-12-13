# Verified Releases & Security

Every GitHub Release publishes:
- Prebuilt `.hex` files for all 6 ATmega32U4 targets
- `SHA256SUMS-firmware.txt`
- Keyless Sigstore Cosign bundle (`SHA256SUMS-firmware.txt.sigstore.json`)
- GitHub build provenance attestations
- SPDX SBOM (`rubberotter-sbom.spdx.json`)

## Verify Downloaded Firmware

```bash
python3 scripts/verify_release.py   --checksums SHA256SUMS-firmware.txt   --dir .   --cosign
```

For vulnerability reporting and response SLAs, see [`SECURITY.md`](https://github.com/AtaCanYmc/RubberOtter/blob/main/SECURITY.md).
