[![Ubuntu 26.04](https://github.com/DavidAce/CMakeTemplate/actions/workflows/ubuntu26.yml/badge.svg)](https://github.com/DavidAce/CMakeTemplate/actions/workflows/ubuntu26.yml)
[![Windows 2025](https://github.com/DavidAce/CMakeTemplate/actions/workflows/windows2025.yml/badge.svg)](https://github.com/DavidAce/CMakeTemplate/actions/workflows/windows2025.yml)

# CMake Template

A C++20 project template with CMake, tests, examples, and benchmarks.

## Requirements

- A C++20 compiler.
- CMake 3.26 or newer.

### Optional dependencies

- Conan 2.25 or newer to download and build dependencies with the `*-pkg-conan` presets. Otherwise, install the libraries yourself;
  CMake finds them with `find_package`. The Conan integration needs CMake 3.27 or newer.
- Ninja for the `ninja*` presets.
- Visual Studio on Windows for the `windows-vs*` presets.

You can also run CMake without a preset and choose another build tool, such as Make.

## Build

Install the libraries listed under [Dependencies](#dependencies). CMake uses `find_package` to locate them.
If they are outside the usual search paths, set `CMAKE_PREFIX_PATH` to their installation directory:

```sh
git clone https://github.com/DavidAce/CMakeTemplate.git
cd CMakeTemplate
cmake --preset=ninja -DCMAKE_PREFIX_PATH="/path/to/dependencies"
cmake --build --preset=ninja
```

On Windows with Visual Studio, use:

```sh
cmake --preset=windows-vs -DCMAKE_PREFIX_PATH="C:/path/to/dependencies"
cmake --build --preset=windows-vs
```

Omit `CMAKE_PREFIX_PATH` if CMake already finds your libraries. Both examples build in Release.
The executable is at `build/<preset>/Release/CMT` (`CMT.exe` on Windows).

### Optional Conan integration

Conan can download and build the dependencies for you. From the project directory, run:

```sh
python -m pip install "conan>=2.25,<3"
conan profile detect
cmake --workflow --preset=ninja-pkg-conan
```

On Windows with Visual Studio, use `cmake --workflow --preset=windows-vs-pkg-conan` instead.

## Presets

| Preset                 | Build tool         | Dependencies                |
|------------------------|--------------------|-----------------------------|
| `ninja`                | Ninja Multi-Config | Usual `find_package` search |
| `windows-vs`           | Visual Studio, x64 | Usual `find_package` search |
| `ninja-pkg-conan`      | Ninja Multi-Config | Installed by Conan          |
| `windows-vs-pkg-conan` | Visual Studio, x64 | Installed by Conan          |

The presets leave compiler selection to your system. For Ninja, you can choose a compiler with `CC` and `CXX`; use a
separate build directory when changing compilers. Run Ninja with MSVC from a Visual Studio developer terminal. Leave
`CMAKE_GENERATOR` unset when using the Visual Studio presets.

Compiler flags use CMake's defaults. Extra warnings and development settings are kept in the GitHub Actions
configuration.

## Tests and examples

Tests, examples, benchmarks, OpenMP, and MPI are off by default. To build and run tests:

```sh
cmake --preset=ninja -DCMT_BUILD_TESTS=ON
cmake --build --preset=ninja
ctest --preset=ninja
```

For Debug, add `--config Debug` to the build command and `--build-config Debug` to the test command. The same commands
work with `windows-vs`.

Other options are `CMT_BUILD_EXAMPLES`, `CMT_BUILD_BENCH`, `CMT_ENABLE_OPENMP`, and `CMT_ENABLE_MPI`. Set them with
`-D<OPTION>=ON` when configuring. OpenMP and MPI need the corresponding libraries installed.

## Dependencies

The project uses h5pp for HDF5 files, Eigen for linear algebra, fmt and spdlog for formatting and logging, pcg-cpp for
random numbers, and CLI11 for command-line arguments. Tests use doctest; benchmarks use nanobench. Versions are listed
in [conanfile.txt](conanfile.txt).

Conan currently selects h5pp 1.11.3, Eigen 5.0.0, spdlog 1.17.0, and fmt 12.1.0. Eigen 5.0.1 is outside h5pp's current
Conan requirements. The project accepts Eigen 5.x; Conan also applies h5pp's version limit.

## GitHub Actions

The workflows are configured to build and test Debug with Conan on Ubuntu 26.04 (GCC 15 and Clang 22) and Windows 2025
(MSVC). Tests, examples, benchmarks, and OpenMP are enabled on both systems; MPI is enabled on Linux. Ubuntu also uses
ccache to reuse previous compilation results. Coverage is not collected.
