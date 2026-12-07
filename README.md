# linux-apex

APEX Linux's kernel package: an independently built, independently distributed
kernel derived from the [CachyOS kernel packaging](https://github.com/CachyOS/linux-cachyos)
(EEVDF scheduler, Clang thin LTO, CachyOS performance configuration and patchset).

Built remotely by GitHub Actions on every `PKGBUILD`/`config` change
(workflow: [`.github/workflows/build.yml`](.github/workflows/build.yml)); the
**unsigned** `*.pkg.tar.zst` packages land in the run's artifacts. Packages are
downloaded, **signed with the APEX repository key, and published in the `[apex]`
repository** — never from CI, which by design never sees signing key material.

Flavor knobs (PKGBUILD build options, settable via workflow `env`):

| Option | Default | Meaning |
|---|---|---|
| `_cpusched` | `eevdf` | `bore`, `bmq`, `hardened`, … also available |
| `_use_llvm_lto` | `thin` | `none` → gcc build (`linux-apex-gcc`) |
| `_build_zfs` / `_build_nvidia_open` | `no` | optional out-of-tree modules |

Licensing and provenance: see [ATTRIBUTION.md](ATTRIBUTION.md).
