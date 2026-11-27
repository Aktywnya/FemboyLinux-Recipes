# thigh recipe repository 💗

This is the source of truth for Femboy Linux recipes. The `recipes/` directory
in the bootstrap tree is a working copy; end users never edit it.

Repository: https://github.com/Aktywnya/FemboyLinux-Recipes

## Layout

Recipes are sorted by the first letter of the package name:

```
recipes/
  F/fastfetch.recipe
  G/glibc.recipe
  N/neovim.recipe      # example - add your own
  T/thigh.recipe
```

- `a-z` -> `A-Z`
- digits and other characters -> `_/`

`thigh` finds a recipe without the directory:

```sh
thigh peek neovim
thigh crush neovim
```

The old flat layout (`recipes/neovim.recipe`) still works as a fallback.

## Publishing changes

1. Add or change `X/name.recipe`, with a pinned `source` and `sha256`.
2. Commit and push to `main`.
3. Users update the system from inside Femboy Linux:

```sh
thigh dress       # HTTPS fetch of this repo, then rebuild changed packages
```

`dress` is the one universal update command: it combines `apt update` and
`apt upgrade`. `THIGH_OFFLINE=1` reuses cached metadata. `./build.sh repo update`
is a bootstrap/developer tool and is not part of the installed system.

## thigh itself

The package manager lives in a separate repository:
https://github.com/Aktywnya/FemboyLinux-Thigh

`T/thigh.recipe` builds it from a pinned commit. `thigh crush thigh` upgrades
the package manager like any other package - no rebootstrap, no reinstall.

## Recipe format

`name`, `version`, `source`, `sha256`, `deps`, `configs`, optional
`flags = nostd` (keep native C/C++ language defaults, used by gcc/llvm) and one
or more `build = ...` lines (continuation with `\`). Every tarball must have a
pinned `sha256`; `thigh` verifies it before building.

## Dev tools

`make`, `binutils`, `gmp`, `mpfr`, `mpc` and `gcc` are part of the default image
so source rebuilds work on the installed system. `cmake` and `llvm` are pinned
recipes too, but are optional (large builds, not in the default `CRUSH_LIST`).

Single-file sources ending in `.pem` or `.crt` (for example the pinned Mozilla
CA bundle in `C/ca-certificates.recipe`) are copied verbatim instead of being
unpacked as tarballs.
