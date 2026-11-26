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

```sh
export FEMBOY_RECIPES_URL=https://github.com/<owner>/<repo>/archive/<commit>.tar.gz
export FEMBOY_RECIPES_SHA256=<sha256 archiwum>
./build.sh repo update
```

Bez `FEMBOY_RECIPES_URL` skrypt używa placeholderu
`https://github.com/fem/femboy-recipes/archive/refs/heads/main.tar.gz` i przy
błędzie pobierania zostawia lokalny mirror — dzięki temu bootstrap działa
offline.

## Format przepisu

`name`, `version`, `source`, `sha256`, `deps`, `configs` i jedna lub więcej linii
`build = ...` (kontynuacja przez `\`). Wszystkie tarballe muszą mieć przypięty
`sha256`; `thigh` weryfikuje go przed zbudowaniem.
