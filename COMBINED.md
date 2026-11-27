# OpenMW RTX + Elden Ring combat

This branch (`rtx-elden`) merges two forks:

- **OpenMW RTX** (`xorza/openmw-rtx`, master at `a17ec31916`): OpenMW 0.53 with the ray tracer as its renderer.
- **OpenMW Elden Combat** (`Smthri/openmw-eldenring`, master at `148e2861f2`): OpenMW 0.52 with Elden Ring's
  combat state machine, animation retargeting and music.

The renderer is RTX's, untouched. The gameplay is Elden's, ported onto 0.53. Elden's animations pose the
existing NIF skeletons, and the ray tracer reads those skeletons every frame, so the retargeted animations
reach the traced picture with no renderer change.

## What was changed to make them fit

- **Build**: Elden's sources are listed in RTX's explicit CMake file sets (`components/CMakeLists.txt`,
  `apps/openmw/CMakeLists.txt`). Elden's optional test targets (`BUILD_ELDENCOMBAT_TESTS`,
  `BUILD_ELDENCOMBAT_ONLY`) link RTX's imported targets (`OpenSceneGraph::osg`, `Bullet::Bullet`).
- **SDL3**: RTX is on SDL3 and Elden on SDL2. Elden's controller and keyboard code is renamed to SDL3
  (`SDL_GAMEPAD_BUTTON_SOUTH` for A, `SDL_GAMEPAD_AXIS_RIGHT_TRIGGER`, `arg.scancode`, `SDL_KMOD_SHIFT`, and the
  rest).
- **Combat AI** (`aicombat.cpp`): upstream 0.53 split attack starting (`startAttackIfReady`, at AI reaction ticks)
  from attack holding (`updateAttack`, every frame). That upstream behaviour is kept when Elden combat is off.
  When it is on, Elden's per-frame, facing-gated start runs as `updateEldenNativeAttack`.
- **Settings**: Elden's `[Game]` keys are added to `settings-default.cfg` and `GameCategory`. Elden's three
  animation defaults are kept (`smooth animation transitions`, `turn to movement direction`, `smooth movement`).
  Its graphics defaults (shadows, view distance, water and so on, all for the OpenGL renderer) are dropped,
  because RTX's renderer does not use them.
- **Input**: `A_Last` is 60, so the nine Elden actions (IDs 51-59, persisted in `input_v3.xml`) fit.
- **Save games**: Elden stores its two-handed grip in spare `CreatureStats` flag bits (`0x2000`, `0x4000`),
  which 0.53 does not use.

## Build

Build as RTX documents (`README.md`, `docs/build.md`):

```
./omw bootstrap
./omw release build
./omw release setup <Morrowind folder>
```

Every RTX preset treats warnings as errors with `-Wconversion`. The Elden code was checked against those
warnings with Clang 18, which found and fixed two. The pinned Clang 23 may find more. If a warning stops the
build, re-run with warnings not treated as errors (`-DCMAKE_COMPILE_WARNING_AS_ERROR=OFF`), or report the file.

## Elden Ring data

This step is optional. Without it, combat uses fallback timings and native animations. Follow
`docs/eldenring-installation.md`, sections "Generate Elden Ring data" and "Build and install on Linux". Generate
`components/eldencombat/imported_timings.hpp` **before** building. Then point each `install_eldenring_*.py`
script's `--package` at RTX's runtime folder, `out/release`, which holds `resources/`.

## Not yet verified

- Nothing here has run on a GPU. Compile checks only (below).
- The HUD's lock-on marker projects the target with the camera's view and projection matrices and
  `SceneUtil::AutoDepth::isReversed()`. If the ray tracer's projection differs, the marker may sit off the
  target, but combat is unaffected.
- Elden's changes to the OpenGL lighting shaders and `lightmanager.cpp` were merged, but the ray tracer
  does not use them.

## How it was checked

- Every C++ file the merge touches (56 translation units) was checked for syntax with Clang 18 against
  system OpenSceneGraph, Bullet, MyGUI 3.4.3 and the SDL3 headers. Unmodified RTX master was checked the same
  way as a baseline. The merge has no errors beyond the baseline's (the launcher's generated Qt header,
  which is absent without a CMake configure).
- Elden's standalone combat and AI test suites build and pass.
