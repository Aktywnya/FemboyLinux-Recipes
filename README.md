# Repozytorium przepisów `thigh` 💗

To jest źródło prawdy dla przepisów Femboy Linux. Katalog lokalny w drzewie
bootstrapu (`recipes/`) jest generowanym merchantem pobieranym przez
`scripts/fetch-recipes.sh` z pinowanego archiwum GitHub.

## Układ

Przepisy są sortowane wg pierwszej litery nazwy:

```
recipes/
  F/fastfetch.recipe
  F/findutils.recipe
  G/glibc.recipe
  N/neovim.recipe      # przykład - dodaj własny przepis
  T/thigh.recipe
```

- `a–z` → `A–Z`
- cyfra lub znak specjalny → `_/`

`thigh` znajdzie przepis bez podawania folderu:

```sh
thigh peek neovim
thigh crush neovim
```

Fallback dla starego, płaskiego układu (`recipes/neovim.recipe`) nadal działa.

## Publikacja zmian

1. Dodaj/zmień `X/nazwa.recipe`.
2. Zrób commit i tag (najlepiej pinowany commit, nie ruchome `main`).
3. Ustaw w środowisku bootstrapu:

Repo: https://github.com/Aktywnya/FemboyLinux-Recipes

```sh
export FEMBOY_RECIPES_URL=https://github.com/Aktywnya/FemboyLinux-Recipes/archive/<commit>.tar.gz
export FEMBOY_RECIPES_SHA256=<sha256 archiwum>
./build.sh repo update
```

Bez `FEMBOY_RECIPES_URL` bootstrap używa commitu pinowanego w
`scripts/fetch-recipes.sh` (w repozytorium `FemboyLinux`) — ten pin nie jest
trzymany w tym repo, żeby nie był samoakreferencyjny. Przy błędzie pobierania
zostaje lokalny mirror, więc bootstrap działa offline. Świadomie wybraną gałąź
można pobrać przez `FEMBOY_RECIPES_REF=main`.

## Format przepisu

`name`, `version`, `source`, `sha256`, `deps`, `configs` i jedna lub więcej linii
`build = ...` (kontynuacja przez `\`). Wszystkie tarballe muszą mieć przypięty
`sha256`; `thigh` weryfikuje go przed zbudowaniem.
