# CMake Build Guide for GenericUpdater

This project supports building with CMake in addition to Visual Studio. The Visual Studio solution (`genUp4win.sln`) remains the reference build, see [Building from source](README.md#building-from-source) in the README.

## Prerequisites

- CMake 3.20 or higher (4.2 or higher for the "Visual Studio 18 2026" generator; `cmake --help` lists the generators that your version supports)
- The MSVC toolchain with C++23 support, for example Visual Studio 2026 with the *Desktop development with C++* workload (the CMake files use MSVC compiler and linker options)
- The *C++ ATL* component of Visual Studio, because the code uses `atlstr.h`
- Windows SDK

## Building with CMake

### Using Command Line

Run the commands from the repository root.

1. Generate build files in the `build` directory:
```bash
cmake -S . -B build
```

For a specific generator and platform (e.g., Visual Studio 2026, 64-bit; use `-A Win32` for a 32-bit build):
```bash
cmake -S . -B build -G "Visual Studio 18 2026" -A x64
```

2. Build the project:
```bash
cmake --build build --config Release
```

Or for Debug:
```bash
cmake --build build --config Debug
```

`genUp4win.dll` and `DemoApp.exe` are written together to `build\bin\<config>\`, for example `build\bin\Release\`, so that `DemoApp` finds the DLL when it starts. The import library `genUp4win.lib` is written to `build\genUp4win\<config>\`.

With a single-configuration generator such as Ninja, choose the configuration when you generate the build files. Run the commands from a Developer Command Prompt, so that the compiler is on the `PATH`; the binaries are then written to `build\bin\`:
```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

### Using CMake GUI

1. Open CMake GUI
2. Set "Where is the source code" to the project root directory
3. Set "Where to build the binaries" to a build subdirectory
4. Click "Configure" and select your generator
5. Click "Generate"
6. Click "Open Project" or build from command line

### Using Visual Studio

Open the solution that CMake generated in the build directory (`build\GenericUpdater.slnx` with the "Visual Studio 18 2026" generator), select a configuration and build it. `DemoApp` is the startup project.

## Project Structure

- **genUp4win**: Shared library (DLL) providing update checking functionality
- **DemoApp**: Windows application demonstrating the use of genUp4win library

## Installing

After building, you can install the binaries, the import library and the headers:

```bash
cmake --install build --config Release --prefix /path/to/install
```

`genUp4win.dll` and `DemoApp.exe` are copied to `bin`, `genUp4win.lib` to `lib`, and `genUp4win.h`, `AppSettings.h` and `VersionInfo.h` to `include`.

## Build Configurations

CMake supports the following configurations:
- **Debug**: Includes debug symbols, no optimizations
- **Release**: Optimized build without debug symbols

## Notes

- The project uses precompiled headers for faster compilation
- Resource files (.rc) are automatically included on Windows builds
- The genUp4win library exports its API with `__declspec(dllexport)`, enabled by the `GENUP4WIN_EXPORTS` definition. Do not set `CMAKE_WINDOWS_EXPORT_ALL_SYMBOLS`: together with the precompiled header it adds a bogus `__` symbol to the generated export list and the link of `genUp4win.dll` fails
- `DemoApp.cpp` contains `#pragma comment(lib, ...)` lines that point to the output folders of the Visual Studio solution. The CMake build defines `GENUP4WIN_NO_AUTOLINK` for `DemoApp`, which turns them off; `DemoApp` is linked to `genUp4win` through `target_link_libraries` instead
- Configuring with MSVC writes a `build.bat` helper script to the repository root. It configures and builds the Release configuration with the "Visual Studio 18 2026" generator
