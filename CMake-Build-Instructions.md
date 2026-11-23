This page describes how to build and install the Magic Lantern Authoring Toolkit library (`libmleatk`, from `mle-atk`) on Linux using CMake. The CMake build produces the same files as the autotools build and installs them under `$MLE_ROOT`.

Only the Linux rehearsal build is available with CMake. The Windows builds use Visual Studio solutions and the Qt build is not covered here.

## Prerequisites

### Magic Lantern core

`libmleatk` is built against the headers of the Magic Lantern core. Build and install these into `$MLE_ROOT` first, in this order:

1. `mle-core-util`
2. `mle-core-math`
3. `mle-core-dwp`
4. `mle-core-dpp`
5. `mle-core-mlert`

See the CMake build instructions for each of those repositories.

### Magic Lantern parts

The player source (`MlePlayer.cxx`) includes the 3D set and camera role headers (`mle/iv3dset.h`, `mle/3dcamc.h`) from `mle-parts`. Build and install these parts into `$MLE_ROOT` as well, in this order:

1. props
2. mediaref
3. roles
4. sets

See [*Building mle-parts with CMake*](https://github.com/magic-lantern-studio/mle-parts/wiki/CMake-Build-Instructions) for the steps, including how to build the Coin and SoXt libraries that the roles and sets need. Only the headers installed by these parts are needed to build `libmleatk`.

### Environment

`MLE_ROOT` is the Magic Lantern installation directory. If it is not set, the build uses `/opt/MagicLantern`.

```bash
export MLE_ROOT=/opt/MagicLantern
```

Pass the same location as `CMAKE_INSTALL_PREFIX` so the library is installed next to the core.

### Tools and packages (Ubuntu 24.04)

```bash
sudo apt-get update
sudo apt-get install -y build-essential cmake libx11-dev libxt-dev
```

The X11 packages provide the X11 headers included by the player and by the Magic Lantern runtime headers.

## Building

```bash
cd mle-atk
cmake -S ATK/linux/rehearsal -B build/libmleatk -G "Unix Makefiles" \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=$MLE_ROOT \
    -DCMAKE_PREFIX_PATH=$MLE_ROOT
cmake --build build/libmleatk --parallel 4
cmake --install build/libmleatk
```

The configure step stops with an error naming the missing file if one of these is not found:

- `$MLE_ROOT/include/mle/mlTypes.h` (`mle-core-util`)
- `$MLE_ROOT/include/mle/DwpItem.h` (`mle-core-dwp`)
- `$MLE_ROOT/include/math/transfrm.h` (`mle-core-math`)
- `X11/Xlib.h` (the X11 development files)

A missing mlert or mle-parts header is reported by the compiler instead (see Troubleshooting).

### Debug builds

Use `-DCMAKE_BUILD_TYPE=Debug`. A Debug build defines `MLE_DEBUG`, disables optimization, and adds a `d` suffix to the library name (`libmleatkd.so`), as the other Magic Lantern CMake builds do. Release and Debug can be installed side by side.

## What gets installed

All paths are relative to `$MLE_ROOT`.

| File | Location |
|------|----------|
| `libmleatk.so.1.0.0` (with `libmleatk.so.1` and `libmleatk.so` links) | `lib/rehearsal` |
| `AtkBasicArray.h`, `AtkCommonStructs.h`, `AtkWire.h`, `AtkWired.h`, `AtkWireFunc.h`, `AtkWireMsg.h`, `mleatk_rehearsal.h`, `MlePlayer.h` | `include/mle` |

The library is built from `AtkBasicArray.cxx`, `AtkWire.cxx`, `AtkWired.cxx`, `AtkWireFunc.cxx`, `AtkWireMsg.cxx` and `MlePlayer.cxx`. Like the autotools build, it is not linked against the Magic Lantern libraries; the symbols are resolved by the program that loads it.

The build also compiles `exampleProgram`, a small template program linked against `libmleatk`. It is not installed.

### Qt

`MlePlayer` uses Qt types only when `MLE_QT` is defined. The CMake build does not define it (as with the autotools build), so the X11 code path is used and Qt is not needed.

## Uninstalling

The `uninstall` target removes the files listed in `install_manifest.txt`:

```bash
cmake --build build/libmleatk --target uninstall
```

## Continuous integration

The GitHub Actions workflow `.github/workflows/continuous-integration-ubuntu-24.04.yml` builds the Release and Debug configurations on Ubuntu 24.04 on every push to `master`, and can also be started manually.

It downloads the latest `mle-parts-sets-ubuntu-24.04-<type>` artifact (which contains the core, mlert, and mle-parts headers needed by the player) into `$MLE_ROOT`, builds and installs the library, and uploads the installed files as `mle-atk-ubuntu-24.04-<type>`, where `<type>` is `Release` or `Debug`. The `mle-loaders` workflow downloads that artifact in turn.

## Troubleshooting

| Message | Cause and fix |
|---------|---------------|
| `Could not find .../include/mle/mlTypes.h`, `mle/DwpItem.h` or `math/transfrm.h` | `mle-core-util`, `mle-core-dwp` or `mle-core-math` is not installed in `$MLE_ROOT`. Install it first. |
| `Could not find X11/Xlib.h` | Install `libx11-dev`. |
| `fatal error: mle/MleStageFuncs.h: No such file or directory` | `mle-core-mlert` is not installed in `$MLE_ROOT`. |
| `fatal error: mle/iv3dset.h: No such file or directory` or `mle/3dcamc.h` | The `mle-parts` sets and roles are not installed in `$MLE_ROOT`. Install them first. |
| `fatal error: X11/Intrinsic.h: No such file or directory` | Install `libxt-dev`. |
