# GTA IV recomp build (private)

CI build of [LibertyRecomp](https://github.com/OZORDI/LibertyRecomp) — static
recompilation of the Xbox 360 release of Grand Theft Auto IV — on a Linux runner.

- `data/default.xex` is from the owner's own USA disc, used only as build input.
- The workflow clones the upstream project, fetches its submodules, and builds the
  `linux-release` preset.
- The binary is uploaded as the `liberty-bins` artifact.
