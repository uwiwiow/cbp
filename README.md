# cbp

`cbp` (Cmake Build Project) is an interactive CMake project generator for small C projects. Run it from a project root and it will discover source files, generate `CMakeLists.txt`, optionally configure, build, and run the project, and finally open the generated file with `$EDITOR`.

## Features

- Detects `.c`, `.h`, and optional precompiled `.o` files in the project root and recursively under `src/`.
- Supports C23, experimental C2y, C17, C11, and C99.
- Generates either explicit source lists or `GLOB`/`GLOB_RECURSE` rules with `CONFIGURE_DEPENDS`.
- Loads reusable CMake packages and targets from a user configuration file.
- Generates a `run` target with clearly separated program output.
- Protects an existing `CMakeLists.txt` from accidental replacement.
- Uses the installed CMake version as `cmake_minimum_required`.

## Requirements

- Bash 4 or newer
- CMake
- A C compiler supported by CMake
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

Open a terminal in the root of a C project and run:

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

Object files are compiler- and platform-specific build artifacts. `cbp` detects `.o` files but does not include them unless explicitly requested. Avoid adding an object when its corresponding `.c` file is already part of the project, because that can produce duplicate symbols.

## Version

Current release: `1.0.0`
