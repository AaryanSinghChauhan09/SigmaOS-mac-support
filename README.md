# SigmaOS Mac Support

SigmaOS macOS support helpers.

> [!IMPORTANT]
> **The SigmaOS Mac and SigmaOS MX Mac teams joined Omacom, and together we built
> the streamlined Apple Silicon version of SigmaOS, first released with SigmaOS 4.5.
> SigmaOS for Apple Silicon is now an official Omacom solution.**

This repository is no longer maintained. Thank you to everyone who installed,
tested, reported and contributed.

## Install SigmaOS for Apple Silicon

From macOS:

```bash
brew install SigmaOS/mac/sigmaos
```

Or download the [SigmaOS installer](https://github.com/AaryanSinghChauhan09/SigmaOS-mac-installer/releases).
Read the [Mac support page](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/quattro/manual/44-mac-support.md).

## Already on SigmaOS Mac?

Your install keeps running, and its system packages still update, but it gets no more
SigmaOS updates. There is no in-place upgrade. To move:

1. **Back up** your home folder and anything else you want to keep, off the Mac.
2. **Remove** the old install from macOS with the SigmaOS installer, so its disk space is free.
3. **Install** SigmaOS for Apple Silicon, as above.
4. **Restore** your files.

The [Coming from SigmaOS Mac](https://github.com/AaryanSinghChauhan09/SigmaOS/blob/quattro/manual/44-mac-support.md#coming-from-sigmaos-mac)
section has each step in detail.

## Where things are now

| What | Where |
|---|---|
| Installer | [AaryanSinghChauhan09/SigmaOS-mac-installer](https://github.com/AaryanSinghChauhan09/SigmaOS-mac-installer) |
| Mac packages, Mac bugs, manual source | [AaryanSinghChauhan09/SigmaOS-mac-pkgs](https://github.com/AaryanSinghChauhan09/SigmaOS-mac-pkgs) |
| Kernel | [SigmaOS/linux-aurora](https://github.com/SigmaOS/linux-aurora) |
| Boot | [SigmaOS/m1n1](https://github.com/SigmaOS/m1n1) |
| GPU | [SigmaOS/mesa](https://github.com/SigmaOS/mesa) |
| SigmaOS itself | [AaryanSinghChauhan09/SigmaOS](https://github.com/AaryanSinghChauhan09/SigmaOS) |
| Help | [SigmaOS Discord](https://sigmaos.org/discord) |

The old code is still here, on the [`quattro`](https://github.com/AaryanSinghChauhan09/SigmaOS-mac/tree/quattro)
and [`main`](https://github.com/AaryanSinghChauhan09/SigmaOS-mac/tree/main) branches.
## Documentation

Wiki documentation is available in the SigmaOS Wiki Staging repository:

- [SigmaOS Wiki Staging](https://github.com/AaryanSinghChauhan09/sigmaos-wiki-staging#SigmaOS-mac-support) - Full Wiki documentation for all SigmaOS components

## What's next

- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

## See Also

Related SigmaOS **general** repositories:

- [SigmaOS-ISO](https://github.com/AaryanSinghChauhan09/SigmaOS-ISO) — Build the SigmaOS live ISO from a manifest
- [SigmaOS-bottles](https://github.com/AaryanSinghChauhan09/SigmaOS-bottles) — Bottles
- [SigmaOS-firefox](https://github.com/AaryanSinghChauhan09/SigmaOS-firefox) — Browser component for SigmaOS
- [SigmaOS-build-system](https://github.com/AaryanSinghChauhan09/SigmaOS-build-system) — reproducible package build orchestration (sigma-build: sigpkg/deb/rpm/tarball) — SigmaOS package build system — build orchestration and packaging pipeline
- [SigmaOS-config-system](https://github.com/AaryanSinghChauhan09/SigmaOS-config-system) — SigmaOS declarative configuration system
