# Attribution and licensing — linux-apex

`linux-apex` is APEX Linux's kernel package. It is **derived from the CachyOS
kernel packaging** and would not exist without the CachyOS project's work.

## Provenance

| Component | Source | License |
|---|---|---|
| PKGBUILD (packaging logic) | Fork of [CachyOS/linux-cachyos](https://github.com/CachyOS/linux-cachyos) (`linux-cachyos/PKGBUILD`, kernel 7.3.7, commit pinned via `_patchsource`) | GPL-3.0-or-later (repo) / GPL-2.0-only (kernel pkg) |
| Kernel source | [CachyOS/linux](https://github.com/CachyOS/linux) release tarballs (upstream Linux + CachyOS topic branches) | GPL-2.0-only |
| Kernel config | CachyOS shipped config (recovered from the APEX ISO's `linux-cachyos` 7.3.7 package via IKCONFIG) | GPL-2.0-only |
| BORE scheduler patch | [firelzrd/bore-scheduler](https://github.com/firelzrd/bore-scheduler), fetched at build time | GPL-2.0-only |
| EEVDF scheduler | Upstream Linux (Peter Zijlstra) | GPL-2.0-only |
| BMQ / prjc patch (optional flavor) | [alfredchen/linux-prjc](https://gitlab.com/alfredchen/linux-prjc), fetched at build time | GPL-2.0-only |
| Misc patches | [CachyOS/kernel-patches](https://github.com/CachyOS/kernel-patches), commit-pinned in PKGBUILD | GPL-2.0-only |

## Compliance

- This repository is public; the built packages' complete source is obtainable
  from the sources listed above, as required by the GPL.
- Upstream maintainer/contributor credits are retained in the PKGBUILD header.
- The CachyOS kernel tarball PGP fingerprints (Eric Naim, Peter Jung) are kept
  in `validpgpkeys` so upstream signature verification stays possible.
- The name "CachyOS", its logos and trademarks are **not** used for APEX
  branding: our package is `linux-apex`, `KBUILD_BUILD_HOST=apex`. The string
  "cachyos" appears only as upstream source URLs, upstream scheduler option
  names and compatibility `provides` entries.

## Upstream tracking

The reference clone of CachyOS/linux-cachyos (with full git history) is kept
out of this repository at `kernel/linux-cachyos/` in the APEX workspace for
rebasing future upstream changes.
