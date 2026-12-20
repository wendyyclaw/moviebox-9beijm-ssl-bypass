# MovieBox (com.community.oneroom) — SSL bypass build

Patched with ApkPatcher v2.0 (APKEditor path, multi-device wrapper).

## Source
- Input: 9beijm.apk (v4.0.04.1123.moviebox_invite_int, versionCode 50020137)
- Packer: iJiami (real dex encrypted in assets; classes.dex is the shell stub)

## Changes
- AndroidManifest: `android:usesCleartextTraffic="true"`, `android:networkSecurityConfig="@xml/network_security_config"`
- `res/xml/network_security_config.xml`: base-config cleartext permitted, trust anchors = embedded CA (Techno_India) + system + user, `overridePins="true"`
- `res/raw/Techno_India.pem` added
- Signature: debug/v2+v3 (ApkSig). Uninstall the original app before installing.

## Limits
- smali-level SSL hooks (X509TrustManager / CertificatePinner / getAcceptedIssuers) did NOT land:
  the dex is a shell stub, so there were no target methods. `classes.dex` is byte-identical to stock.
- Native pinning (if any, inside libijm_linker.so / other .so) is not covered by NSC.

## Verify
apksigner verify: v2 true, v3 true, 1 signer.
