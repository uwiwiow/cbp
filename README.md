# cbp

`cbp` (CMake Build Project) is an interactive CMake project generator for small C and C++ projects. Run it from a project root and it will discover source files, generate `CMakeLists.txt`, optionally configure, build, and run the project, and finally open the generated file with `$EDITOR`.

## Features

- Asks for a project name, defaulting to the root directory name.
- Supports C and C++ projects and their common source and header extensions.
- Supports C23, experimental C2y, C17, C11, and C99.
- Supports C++23, experimental C++26, C++20, C++17, and C++14.
- Generates either explicit source lists or `GLOB`/`GLOB_RECURSE` rules with `CONFIGURE_DEPENDS`.
- Lets you choose which subdirectories are searched recursively.
- Loads reusable CMake packages and targets from a user configuration file.
- Generates a `run` target with clearly separated program output.
- Protects an existing `CMakeLists.txt` from accidental replacement.
- Uses the installed CMake version as `cmake_minimum_required`.

## Requirements

- Bash 4 or newer
- CMake
- A C or C++ compiler supported by CMake
- `find` and `sort`

## Installation

Clone the repository and install the script somewhere in `PATH`:

```sh
git clone https://github.com/uwiwiow/cbp
cd cbp
install -Dm755 cbp "$HOME/.local/bin/cbp"
```

Make sure `$HOME/.local/bin` is included in `PATH`.

## Usage

Open a terminal in the root of a C or C++ project and run:

```sh
cbp
```

The project may keep files directly in its root, under `src/`, or both:

```text
example/
├── main.c
└── src/
    ├── application.c
    └── application.h
```

The assistant asks for the project name, language, language standard, file discovery mode, optional recursive directories, and configured libraries.

When using `GLOB_RECURSE`, files directly in the project root are always included. Enter additional directories as a comma-separated list:

```text
src, lib, vendor/module
```

Only relative subdirectories inside the project root are accepted. Enter `-` when prompted to skip recursive directories.

## Library configuration

Libraries are defined in:

```text
$XDG_CONFIG_HOME/cbp/config
```

When `XDG_CONFIG_HOME` is not set, `cbp` uses:

```text
~/.config/cbp/config
```

Add one library per line. When the CMake package and imported target have the same name, use:

```ini
library=raylib
```

This generates:

```cmake
find_package(raylib REQUIRED)
target_link_libraries(project_name PRIVATE raylib)
```

When the package and target names differ, separate them with `|`:

```ini
library=Threads|Threads::Threads
library=fmt|fmt::fmt
```

During project generation, `cbp` asks separately whether each configured library should be added.

## Build commands

The generated project supports these commands:

```sh
cmake -S . -B build
cmake --build build
cmake --build build --target run
```

The `run` target builds the executable first and prints a separator before program output.

## micro bindings

Add the following entries to `~/.config/micro/bindings.json`:

```json
{
    "F5": "SaveAll,command:term cmake -S . -B build",
    "F8": "SaveAll,command:term cmake --build build",
    "F9": "SaveAll,command:term cmake --build build --target run"
}
```

Start `micro` from the project root so every command runs in the correct directory. Run `reload` from the `micro` command bar after changing bindings in an existing session.

## Precompiled objects

Object files are compiler- and platform-specific build artifacts. `cbp` detects `.o` files but does not include them unless explicitly requested. Avoid adding an object when its corresponding source file is already part of the project, because that can produce duplicate symbols.

## Version

Current release: `1.0.0`
