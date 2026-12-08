GitHub Actions is used to perform continuous integration for the mle-atk project.

See https://github.com/magic-lantern-studio/mle-atk/actions.

## Continuous Integration Build (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-atk/actions/workflows/continuous-integration-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-atk/actions/workflows/continuous-integration-ubuntu-24.04.yml/badge.svg" alt="Build (Ubuntu 24.04)"></a>

The workflow [continuous-integration-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-atk/blob/master/.github/workflows/continuous-integration-ubuntu-24.04.yml) runs on every push to `master`, and can also be started manually from the Actions page ("Run workflow"). It builds the Release and Debug configurations:

1. It downloads the latest `mle-parts-sets-ubuntu-24.04-<type>` artifact into `$MLE_ROOT`. The artifact contains the headers and libraries that the ATK depends on.
2. It builds and installs the ATK library (`libmleatk`) with CMake.
3. It uploads the installed files as the artifact `mle-atk-ubuntu-24.04-<type>`.

`<type>` is `Release` or `Debug`. See [CMake Build Instructions](CMake-Build-Instructions) to build on your own system.

## Continuous Integration Build (Windows, Visual Studio 2022)

<a href="https://github.com/magic-lantern-studio/mle-atk/actions/workflows/continuous-integration-windows-msvc17.yml"><img src="https://github.com/magic-lantern-studio/mle-atk/actions/workflows/continuous-integration-windows-msvc17.yml/badge.svg" alt="Build (Windows, Visual Studio 2022)"></a>

The workflow [continuous-integration-windows-msvc17.yml](https://github.com/magic-lantern-studio/mle-atk/blob/master/.github/workflows/continuous-integration-windows-msvc17.yml) runs on every push to `master`, and can also be started manually. It runs on a `windows-2022` runner and builds the Release configuration only, because the upstream artifacts have only Release libraries:

1. It downloads the latest `mle-parts-sets-windows-Release` artifact into `%MLE_ROOT%`, and the `third-party-windows-2022` artifact, which contains Coin.
2. It builds the solution `ATK\win32\build\msvc17\ATK.sln` with msbuild: the ATK library of the rehearsal player, the static library of the tools and the installer package.
3. It uploads the installed files as the artifact `mle-atk-windows-Release`.

See [Windows Build Instructions](Windows-Build-Instructions) to build on your own system.

## Unit Tests (Ubuntu 24.04)

<a href="https://github.com/magic-lantern-studio/mle-atk/actions/workflows/unit-tests-ubuntu-24.04.yml"><img src="https://github.com/magic-lantern-studio/mle-atk/actions/workflows/unit-tests-ubuntu-24.04.yml/badge.svg" alt="Unit Tests (Ubuntu 24.04)"></a>

The workflow [unit-tests-ubuntu-24.04.yml](https://github.com/magic-lantern-studio/mle-atk/blob/master/.github/workflows/unit-tests-ubuntu-24.04.yml) runs after a successful Ubuntu 24.04 build of `master`, and can also be started manually. For the Release and Debug configurations:

1. It checks out the commit that was built.
2. It downloads the ATK artifact of that build and the library of the latest `mle-loaders-ubuntu-24.04-<type>` artifact.
3. It builds the tests in `ATK/test/linux/libAtk-test` and runs them with `ctest`.

The unit tests are not run on Windows.
