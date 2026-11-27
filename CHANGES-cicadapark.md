# Changes in this copy

This repository is Cicada Park's copy of [https://github.com/scikit-image/scikit-image](https://github.com/scikit-image/scikit-image) at `v0.26.0` (commit `ee0a7a3ebd9a`), with the fixes
below, one commit each on the branch `cicadapark/main` (tag `cp-v0.26.0-1`). Each fix also has its own branch,
cut from the base tag `base/v0.26.0`. The upstream licence and notice files are unchanged.

Report bugs to the upstream project, unless they are in one of these fixes.

## Fixes

- ee1cc067e marching_cubes: let neighbouring cubes agree at a face saddle tie (gh-8109)

## Modified files

| File | Why |
|---|---|
| `src/skimage/measure/_marching_cubes_lewiner_cy.pyx` | `test_internal()` counts values that are zero up to rounding as non-negative, so the two cubes that share a face whose saddle lies exactly on the level agree (gh-8109: duplicated faces). |
| `tests/skimage/measure/test_marching_cubes.py` | The issue's reproducer and three more tie volumes: no duplicated faces, closed surface, same triangles as the positive limit. |
| `CHANGES-cicadapark.md` | This list. |
| `README.md` | One line at the top that points here. |
