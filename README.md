# `thigh` recipe repository 💗

This is the source of truth for Femboy Linux recipes. The local `recipes/`
directory in the bootstrap tree is a generated mirror fetched by
`scripts/fetch-recipes.sh` from GitHub.

## Channels, not per-edit pins

By default bootstrap follows a **rolling channel** (`main`). You do **not**
bump a hash in `FemboyLinux` every time a recipe changes. Instead:

- the fetcher prints the exact channel commit and records it in
  `.work/recipe-channel` (also shown by `./build.sh status`);
- every recipe pins the **source tarball** with `sha256`, so build inputs stay
  reproducible even when the channel moves;
- `thigh dress` compares installed versions with the new recipes and rebuilds
  only what changed - no reinstall needed;
- if the network is down, the last local mirror is kept and bootstrap continues.

For reproducible releases / CI, pin explicitly:

```sh
export FEMBOY_RECIPES_PIN=<commit-sha>
# or: export FEMBOY_RECIPES_URL=https://github.com/.../archive/<commit>.tar.gz
#     export FEMBOY_RECIPES_SHA256=<archive-sha256>
./build.sh repo update
```

`scripts/pin-recipes.sh <commit>` prints those two exports for a pushed commit.
A different rolling channel can be selected with `FEMBOY_RECIPES_CHANNEL=<name>`.

## Layout

Recipes are grouped by the first letter of their name:

```
recipes/
  F/fastfetch.recipe
  F/findutils.recipe
  G/glibc.recipe
  N/neovim.recipe      # example - add your own
  T/thigh.recipe
```

- `a–z` → `A–Z`
- digits and special characters → `_/`

`thigh` finds a recipe without needing the folder:

```sh
thigh peek neovim
thigh crush neovim
```

The old flat layout (`recipes/neovim.recipe`) still works as a fallback.

## Publishing changes

Repo: https://github.com/Aktywnya/FemboyLinux-Recipes

1. Add or edit `X/name.recipe` and update its `version` / `sha256`.
2. Commit and push to `main` (or to your chosen channel).
3. On the bootstrap host: `./build.sh repo update`.
4. In an existing system: `thigh dress` rebuilds changed packages.

If you change a recipe without bumping `version`, `thigh dress` will not see an
upgrade - bump the version when the built output changes.

## Recipe format

`name`, `version`, `source`, `sha256`, `deps`, `configs`, and one or more
`build = ...` lines (continued with `\`). Every tarball must have a pinned
`sha256`; `thigh` verifies it before building.
