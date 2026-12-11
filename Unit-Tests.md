The unit tests of **libmleatk**, the Magic Lantern Authoring Toolkit (ATK) library, are in the "_ATK/test/linux/libAtk-test_" directory of [mle-atk](https://github.com/magic-lantern-studio/mle-atk). They use [Google Test](https://github.com/google/googletest) and run on the Linux platform. The test plan is "_ATK/test/doc/mle-atk-Test-Plan.docx_".

## Table of Contents
* [What Is Tested](#what-is-tested)
* [Dependencies](#dependencies)
* [Run the Tests Locally](#run-the-tests-locally)
  * [Using Makefile.tests](#using-makefiletests)
  * [Using CMake](#using-cmake)
  * [Running a Subset of the Tests](#running-a-subset-of-the-tests)
  * [Fuzzing What a Player Reads](#fuzzing-what-a-player-reads)
* [Continuous Integration](#continuous-integration)

# What Is Tested

The ATK is the part of Magic Lantern that a tool and a player use to talk to each other: the tool and the player are two processes, and they send messages over a pair of descriptors (the **wire**). The tests cover the messages, the wire, the objects that are wired, the player that sits at the other end, and the stage that it drives.

There are two test programs. _exampleProgram_ has the tests that need nothing but the libraries. _stageProgram_ has the tests of the stage, which are built only with `-DATK_STAGE_TESTS=ON`: they need Coin, SoXt, the stage and sets of mle-parts, and a display. There are 101 tests in _exampleProgram_ (102 in a Debug build, which has one more) and 20 in _stageProgram_. Each Google Test case is registered with ctest under its own name, so a failure names the case that failed and `ctest -R` selects cases.

| Area | Tests | Source | What it checks |
|------|------:|--------|----------------|
| Messages | 20 | _testWireMsg.cpp_ (`WireMsgTest`) | `AtkWireMsg`: a new message has only its header; the constructor keeps its arguments; the name is cut and terminated if it is long, and replaced by `SetMsgName` (without writing beyond the name); a reply is recognized in any case; every type is read back in order, a block is copied to the buffer of the caller, an empty string array, a long string and an empty block keep their place; every reader fails on a message with no data, and a string, a string array or a block without its end, a block longer than the data, and short fixed parameters are errors; the data is replaced by `SetMsgData` and `AllocMsgData`; and the header carries the destination and the synchronous flag |
| Wire | 15 | _testWire.cpp_ (`WireTest`) | `AtkWire`: a message goes from the tool to the player and back, in the order sent; raw writes and messages written in pieces are received whole, and data of any size arrives; messages that arrive before a reply are queued; the peer closing between messages, before a reply, in the middle of a message, or a header with an impossible length is a lost connection; sending reports what is wrong, and sending to a closed reader is an error and not a signal; a received name is terminated; and deleting the wire closes its descriptors and frees the queue |
| Wired objects | 16 | _testWired.cpp_ (`WiredTest`) | `AtkWired`: it keeps its name, wire, identifier and the user data of the tool; a registered function is made by its name, and the functions that it found are kept; a message goes to the function of its name (also a synchronous one, which returns the reply) or to another object, a message to a function without a callback is freed, and an unknown message is reported and dropped; the player takes the identifier of the tool, and `SendID` sends its address; without a wire there is nothing to send or receive; nothing remains of a deleted object; and a message loads the module of its name, which is registered once, and a module without the entry point is not used |
| Arrays | 21 (22 in Debug) | _testBasicArray.cpp_ (`BasicArrayTest`) | `AtkBasicArray`: a new array is empty; elements are added, appended (as zeros), inserted at the start, middle and end (also past the end, which fills with zeros, and a long tail that moves), removed, found and removed by value, and added before another; the array grows, pre-allocates and shrinks without changing the length wrongly; elements of any size are kept whole; assignment copies the elements and not the storage (also to a longer array, an empty one and itself); the array cannot be copy constructed and can be made with `new`. In a Debug build, a wrong index is an assertion |
| Child process | 5 | _testChild.cpp_ (`ChildTest`) | the helper that runs a test in a child process, so that tests of a crash or an abort can run: a normal return is status zero, an exit status is reported, a crash is reported as its signal, a loop ends at the time limit, and an exception is reported |
| Player | 13 | _testPlayerLife.cpp_ (`PlayerCreateTest`, `PlayerSignalTest`), _testPlayerProtocol.cpp_ (`PlayerProtocolTest`) | `MlePlayer`: too few or a bad argument make no player, and the descriptors and the identifier are used (stderr as the error descriptor stays open); the constructor of the player leaves the signal handlers as they are, deleting the player restores the previous ones, and a fatal signal is reported and aborts (the previous abort handler gets the abort); every message reaches its handler, and a message with too few parameters, a name that is too long, data that is not a terminated string, or an unknown message is dropped |
| Actor messages | 9 | _testActorMessages.cpp_ (`ActorMessageTest`) | the messages about the Actors that the player loads: a property of each kind is read and written, a bad value changes nothing, the transform is read and written, a change of a registered property is sent once, the names of a dataset that is not there are none, a reply of the tool that is not a workprint gives nothing, a player with registered properties is deleted cleanly, and the type and the name of an Actor |
| Stage and sets | 20 | _testPlayerStage.cpp_ (`PlayerStageDisplayTest`, in _stageProgram_) | what the messages of the player do to a stage and its sets, with the stage rendering offscreen: the size of the window, play and pause, the background color, the horizon, grid and snapping, the viewer and the edit mode, the global render mode, the functions of the stage and of a set, listing and renaming the sets, the camera of a set, a pick of nothing, loading and unloading a Group or an Actor (whether or not the stage is editing), an Actor in a set, a missing set or Actor still gets a reply, a property of an unloaded Actor is forgotten, a Group or a Scene that cannot be read is an error or ignored, moving to the target without a selection, and messages in a random order |
| Fuzz | 2 | _fuzz/_ | `fuzz-replay` runs the seeds of "_fuzz/seeds_" (messages for the decoders and for each message of the player) through what a player reads from the other process, and `fuzz-mutate` runs 20000 mutations of them (with a fixed seed), both without a crash |

The tests find the plugins that they load (_MleEchoWireFunc_ and _MleBrokenWireFunc_, made in "_plugins_" of the build directory) by their full path, so they can run from any directory. The tests of the stage have `Display` in the name of their fixture.

# Dependencies

To run the tests you need:

| Dependency | Version | Used for |
|------------|---------|----------|
| A C++17 compiler (GCC or Clang) and `make` | | building the tests (`build-essential` on Ubuntu) |
| CMake | 3.10 or greater | configuring the build, and ctest |
| Google Test | | the test framework (`libgtest-dev` on Ubuntu) |
| POSIX threads and `libdl` | | linked by the runner (part of the C library on Linux) |
| X11 development files | | the ATK calls Xlib (`libx11-dev`) |
| **libmleatk** and **libmlert**, in "_$MLE\_ROOT/lib/rehearsal_" | Release or Debug | the library under test, and the Runtime Engine that it needs |
| **libdwp**, **libmlmath** and **libmlutil**, in "_$MLE\_ROOT/lib_" | the same build type | the Core libraries that the ATK needs |

The tests of the stage (`-DATK_STAGE_TESTS=ON`) also need:

| Dependency | Used for |
|------------|----------|
| **Coin** and **SoXt** (add their install directories to `CMAKE_PREFIX_PATH`) | the Inventor stage; see the [mle-parts CMake Build Instructions](https://github.com/magic-lantern-studio/mle-parts/wiki/CMake-Build-Instructions) for building them |
| The parts of **mle-parts**: _Mle3dRole_, _Mle2dRole_, the color map, model and texture map media references, _Mle3dSet_, _Mle2dSet_ and _MleIvStage_, in "_$MLE\_ROOT/lib/rehearsal_" | the stage and the sets that the messages act on |
| **libmlloaders** (from **mle-loaders**), in "_$MLE\_ROOT/lib/rehearsal_" | the loaders that the player uses |
| `libfreeimage-dev`, `libxt-dev` and Motif (`libmotif-dev`) | linked by the stage tests (Motif must be loaded before Xt) |
| A display (or `xvfb`) | the stage renders offscreen but needs an X server |
| clang | optional; only to build the fuzzer with libFuzzer (`-DATKTEST_LIBFUZZER=ON`) |

On Ubuntu, install the tools and Google Test with:
~~~~
$ sudo apt-get install build-essential cmake libgtest-dev libx11-dev
~~~~
and, for the tests of the stage:
~~~~
$ sudo apt-get install freeglut3-dev libfreeimage-dev libxt-dev libxmu-dev libxi-dev libxpm-dev libmotif-dev xvfb
~~~~

If Google Test is not packaged for your system, or is in a place that CMake does not search, build it from source and add its install directory to `CMAKE_PREFIX_PATH`. See [Setting up Google Test](https://github.com/magic-lantern-studio/mle-documentation/wiki/Unit-Testing-for-Linux-Platform#setting-up-google-test).

The environment variable **MLE_ROOT** names the directory where the libraries are installed. If it is not set, the build uses "_/opt/MagicLantern_". The build stops with an error if it cannot find a library (the Debug library has the postfix `d`) in "_$MLE_ROOT/lib/rehearsal_" or "_$MLE_ROOT/lib_". Build and install the libraries first, in the build type that you want to test: mle-core-util, mle-core-math, mle-core-dwp and mle-core-mlert (the rehearsal library), and then libmleatk (see the [CMake Build Instructions](CMake-Build-Instructions)).

>[!Important]
> The tests of the stage need a display. Without one (and without `xvfb-run`), the 20 `PlayerStageDisplayTest` tests **fail**; they are not skipped. Run `ctest -E Display` to leave them out.

# Run the Tests Locally

The tests are built in a build directory of their own. The build type of the tests chooses the libraries that they are linked with: a Release build is linked with the Release libraries, and a Debug build with the libraries with the postfix `d`. Use the same build type for all of the libraries and the tests: the Debug build of the tests defines `MLE_DEBUG`, which changes the layout of some classes of the libraries.

## Using Makefile.tests

From "_$MLE_HOME/build/linux_", with the [Makefile.tests](https://github.com/magic-lantern-studio/mle-core-env/blob/master/build/linux/Makefile.tests) of mle-core-env, which builds the tests with `ATK_STAGE_TESTS=ON` and runs ctest with `xvfb-run` when it is installed:
~~~~
$ make -f Makefile.tests libmleatk-test          # build, in Release and Debug
$ make -f Makefile.tests libmleatk-test_check    # build and run, in Release and Debug
$ make -f Makefile.tests libmleatk-test_clobber  # remove the build folders
~~~~

Use the `_release` and `_debug` variants of a target (`libmleatk-test_check_release`) to run only one of the builds. The build folders, "_libAtk-test\_release_" and "_libAtk-test\_debug_", are made in "_$MLE\_HOME/ATK/test/linux_".

## Using CMake

From the directory of the repository, with `MLE_ROOT` set:
~~~~
$ cmake -S ATK/test/linux/libAtk-test -B build/test \
    -DCMAKE_BUILD_TYPE=Debug \
    -DCMAKE_PREFIX_PATH="$MLE_ROOT"
$ cmake --build build/test --parallel 4
$ ctest --test-dir build/test --output-on-failure
~~~~

This builds the tests that need no display (102 in a Debug build, 101 in Release). To build the tests of the stage as well, add `-DATK_STAGE_TESTS=ON`, add the directories of Coin and SoXt to `CMAKE_PREFIX_PATH` (separate the directories with a semicolon), and run ctest with a display, as CI does:
~~~~
$ cmake -S ATK/test/linux/libAtk-test -B build/test -DCMAKE_BUILD_TYPE=Debug \
    -DATK_STAGE_TESTS=ON -DCMAKE_PREFIX_PATH="$MLE_ROOT;$COIN_ROOT;$SOXT_ROOT"
$ cmake --build build/test --parallel 4
$ xvfb-run -a ctest --test-dir build/test --output-on-failure
~~~~

Use `-DCMAKE_BUILD_TYPE=Release` for the Release libraries. The `-S` and `-B` options need CMake 3.13, and `ctest --test-dir` needs CMake 3.20 (in an older version, run `ctest` in the build directory). A successful run takes a few seconds and ends with (Debug, with the tests of the stage):
~~~~
100% tests passed, 0 tests failed out of 122
~~~~

## Running a Subset of the Tests

Each case is a ctest test, so select them by name:
~~~~
$ cd build/test
$ ctest -E Display                       # everything but the tests of the stage
$ ctest -R Display                       # only the tests of the stage (needs a display)
$ ctest -R "WireTest|WireMsgTest" -N     # list the tests without running them
$ ctest -R "^fuzz"                       # the fuzz tests
~~~~

Or run a program with a Google Test filter. It needs `MLE_ROOT`, and the libraries in the library path (and, for _stageProgram_, Coin and SoXt and a display):
~~~~
$ export MLE_ROOT=/opt/MagicLantern
$ export LD_LIBRARY_PATH=$MLE_ROOT/lib/rehearsal:$MLE_ROOT/lib
$ ./exampleProgram --gtest_list_tests
$ ./exampleProgram --gtest_filter='Wire*'
$ LD_LIBRARY_PATH=$LD_LIBRARY_PATH:$COIN_ROOT/lib:$SOXT_ROOT/lib ./stageProgram --gtest_filter='*TheWindowIsSized'
~~~~

## Fuzzing What a Player Reads

The fuzz target, _fuzzAtk_, feeds files to what a player reads from the other process: the decoders of the message parameters, the wire and the delivery of a message. By default it is built with a driver that replays the files that it is given (the `fuzz-replay` and `fuzz-mutate` tests, which use the seeds in "_fuzz/seeds_"). To fuzz with libFuzzer, configure with clang and `-DATKTEST_LIBFUZZER=ON` (the ctest fuzz tests are then not registered), and use the dictionary "_fuzz/atk.dict_". See the [Fuzz workflow](https://github.com/magic-lantern-studio/mle-atk/blob/master/.github/workflows/fuzz-ubuntu-24.04.yml) for the commands that CI runs, with the ATK built with AddressSanitizer and UndefinedBehaviorSanitizer.

# Continuous Integration

Three workflows run these tests:

* [Unit Tests (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-atk/actions/workflows/unit-tests-ubuntu-24.04.yml) runs after the [Continuous Integration Build (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-atk/actions/workflows/continuous-integration-ubuntu-24.04.yml) workflow succeeds, for the same commit (it can also be started by hand). It runs once for each of the Release and Debug builds: it installs the build tools, `libgtest-dev`, the X11, Motif and FreeImage development files and `xvfb`; downloads the ATK that the build made (the artifact `mle-atk-ubuntu-24.04-Release` or `-Debug`, which has the mle-parts libraries, the Core libraries and the Runtime Engine) and the newest mle-loaders; takes the stage module from the newest mle-parts, with its Coin and SoXt; builds the tests with `-DATK_STAGE_TESTS=ON`; and runs `xvfb-run -a ctest`, as in [Using CMake](#using-cmake).
* [Sanitizers (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-atk/actions/workflows/sanitizers-ubuntu-24.04.yml) builds the ATK and its tests with AddressSanitizer and UndefinedBehaviorSanitizer, and runs the whole suite and the fuzz replay under them. The other libraries are not built with the sanitizers, and leaks are not looked for in the tests of the stage, whose graphics libraries keep what they allocate.
* [Fuzz (Ubuntu 24.04)](https://github.com/magic-lantern-studio/mle-atk/actions/workflows/fuzz-ubuntu-24.04.yml) fuzzes what a player reads with libFuzzer, each week or when started by hand. A crash fails the job and the input is uploaded.

See also [Continuous Integration](Continuous-Integration). The tests are not run on Windows.
