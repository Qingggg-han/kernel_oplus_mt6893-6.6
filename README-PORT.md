# op6893 (MT6893) Linux 6.6 GKI port - source snapshot

Single-commit snapshot of the working tree used for the op6893 (PEPM00)
Linux 6.6 GKI bring-up, exported from branch `kvm_droidspace`
(HEAD 4200710b1b21) on 2026-12-13.

Upstream base: Android GKI common kernel 6.6 (OnePlus mt6833 GKI tree).
Porting overlay (build scripts, configs, docs, patches):
see the separate `op6893-gki66` repository.

This snapshot contains GPL kernel source only. It intentionally does NOT
contain device vendor blobs, firmware, boot images, signing keys, or the
Oplus/MTK device-modules tree.
