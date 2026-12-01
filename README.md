# genUp4win

*genUp4win* is a generic updater for Microsoft Windows. Your program tells it where to find a small XML configuration file on your web server; *genUp4win* compares the version published there with the version of your running program and, when they differ, downloads the installer, verifies its SHA-256 checksum and starts it.

The repository contains two projects:

| Project | Description |
|---------|-------------|
| `genUp4win` | The updater itself: a C++23 dynamic-link library (DLL). |
| `DemoApp` | A Win32 application that demonstrates how to use the library. |

## Table of contents
- [What is genUp4win?](#what-is-genup4win)
- [Who will need it?](#who-will-need-it)
- [Features](#features)
- [How does it work?](#how-does-it-work)
- [The configuration file](#the-configuration-file)
- [API reference](#api-reference)
- [Integrating genUp4win into your application](#integrating-genup4win-into-your-application)
- [Building from source](#building-from-source)
- [DemoApp](#demoapp)
- [Project layout](#project-layout)
- [Security considerations](#security-considerations)
- [Known limitations](#known-limitations)
- [Troubleshooting](#troubleshooting)
- [Third-party components and license](#third-party-components-and-license)
- [Contributing](#contributing)
- [To whom should you say "thank you"?](#to-whom-should-you-say-thank-you)

## What is genUp4win?
*genUp4win* is a Generic Updater running under Microsoft Windows environment. The aim of *genUp4win* is to provide a ready to use and configurable updater which downloads an update package then installs it. By using `URLDownloadToFile` function and PJ Naughter's `AppSettings` library, *genUp4win* is capable of dealing with **https protocol** and processing **XML** data.

## Who will need it?
Being MIT licensed, *genUp4win* can be integrated in both commercial (or closed-source) and open source projects. So if you run a commercial or an open source project under Microsoft Windows and you release your program at regular intervals, then you may need *genUp4win* to notify your users of the new update.

## Features
- Reads your product's name and version from the `VERSIONINFO` resource of your own executable, so there is no separate version file to maintain.
- Downloads the configuration file and the installer with `URLDownloadToFile`, **https** included.
- Uses a plain **XML** configuration file with three entries: the latest version, the download URL and the SHA-256 checksum of the installer.
- Verifies the **SHA-256** checksum of the downloaded installer and refuses to run it when it does not match.
- Reports status, errors and the download percentage through a callback, so that you can show them in your own user interface.
- Provides its status messages in 11 languages (English, Chinese (Simplified), Czech, French, German, Greek, Italian, Romanian, Russian, Spanish and Turkish), following the user's interface language.
- Exports a small API: `GetAppSettingsFilePath`, `WriteConfigFile`, `ReadConfigFile` and `CheckForUpdates`.
- Is **MIT** licensed.

## How does it work?
There are three steps: describe your product, generate a configuration file for each release, and let your program check for updates.

### Step 1: Describe your product
First step is to fill in the **Product Version** (i.e. your own product's version) and the **Product Name** (i.e. the *actual* name of your product) of your program, as in below screenshot:
![ProductVersion.png](ProductVersion.png)

In Visual Studio, open the resource file of your program (*Resource View*, then *Version*) and edit the `ProductName` and `ProductVersion` strings. They are stored in the `VERSIONINFO` resource of your executable, and *genUp4win* reads them from the file that you pass to its functions.

- The **Product Name** becomes the section name in the configuration file and the name of the local file (`<ProductName>.xml`). It must therefore be a valid XML element name: use letters, digits and underscores, and start with a letter. A space or a leading digit is rejected with an error.
- The **Product Version** is compared as text with the version published in the configuration file (see [Known limitations](#known-limitations)).

### Step 2: Generate the configuration file
Second step is to generate the configuration file, using the `WriteConfigFile` function. The result should look like this:
```xml
<?xml version="1.0" encoding="UTF-16" standalone="no"?>
<xml>
    <genUp4win>
        <Version>1.0.0.0</Version>
        <Download>https://www.moga.doctor/freeware/IntelliEditSetup.msi</Download>
        <Checksum>8fb806e66cd14e0c3204d72fbe04e87b2a2e449c5bdb8f05884e9ad020356ae3</Checksum>
    </genUp4win>
</xml>
```

The C++ code to generate the configuration file is:
```cpp
CString strFullPath{ GetModuleFileName() };
WriteConfigFile(strFullPath.GetString(), MSI_OR_EXE_INSTALLATION_FILE);
```

`GetModuleFileName()` is a small helper from `DemoApp.cpp` that returns the full path of the running executable as a `CString`. `MSI_OR_EXE_INSTALLATION_FILE` stands for the URL of your installer, for example `https://www.example.com/setup/MyProductSetup.msi`.

`WriteConfigFile` reads the product name and version from the executable, downloads the installer from the given URL to calculate its SHA-256 checksum, and writes the result to `<ProductName>.xml` in your user profile folder (for example `C:\Users\<you>\genUp4win.xml`).

You normally run it as part of your release process, not on your users' machines:

1. Increase the **Product Version**, then build your program and its installer.
2. Upload the installer to your web server. `WriteConfigFile` downloads it, so it must be reachable first.
3. Call `WriteConfigFile` with the path of the **new** executable and the URL of the installer.
4. Open the generated file and make sure that the `<Checksum>` element is there (see [The configuration file](#the-configuration-file)).
5. Upload the file to your web server, at the URL that your program passes to `CheckForUpdates`.

**Please upload the configuration file to your Web Server.**

### Step 3: Check for updates
Third step is to check for updates, using the `CheckForUpdates` function.

The C++ code to check for updates is:
```cpp
CString strFullPath{ GetModuleFileName() };
g_bNewUpdateFound = CheckForUpdates(strFullPath.GetString(), XML_CONFIGURATION_FILE);
```

`XML_CONFIGURATION_FILE` stands for the URL of the configuration file that you uploaded in step 2, for example `https://www.example.com/setup/MyProduct.xml`. `CheckForUpdates` returns `true` when an update was downloaded, verified and handed over to Windows to run, and `false` when there is nothing to update or something went wrong.

`CheckForUpdates` blocks until it has finished, download included, so call it from a worker thread if your program has a user interface. When it returns `true`, close your program so that the installer can replace its files.

The whole flow looks like this:

```mermaid
sequenceDiagram
Product Owner ->> Web Server: Upload Installation file
Product Owner ->> Web Server: Upload Configuration file
Web Server ->> PC(Client): Download Configuration file
Note right of PC(Client): Analyze the product's version from Web Server
Web Server ->> PC(Client): Download Installation file
```

*genUp4win* is called by your program, for example from a *Check for updates* menu item or at startup. In detail, `CheckForUpdates` does the following:

1. Reads the `ProductName` and `ProductVersion` strings from the executable that you pass to it.
2. Downloads the configuration file to a temporary file, reads the `Version`, `Download` and `Checksum` entries from the section named after the product, and deletes the temporary file again.
3. Compares the published `Version` with the local `ProductVersion`. If they are the same, it stops and returns `false`.
4. Downloads the installer to a temporary file and reports the progress through the callback.
5. Calculates the SHA-256 checksum of the downloaded file and compares it with the published one (unless the published checksum is empty). If they differ, it reports an error, plays the system error sound, deletes the downloaded file and returns `false` without running anything.
6. Runs the downloaded installer (by default an **msi**, see [Known limitations](#known-limitations)) through the Windows shell and returns `true`. The installer is the one temporary file that is not deleted at this point, because the installation still needs it after your program has quit. If Windows cannot start it, it reports an error, deletes the installer and returns `false`.

## The configuration file
The configuration file is the XML file, hosted on your web server, that describes the latest release of your product. `WriteConfigFile` creates it and `CheckForUpdates` reads it. The example in [step 2](#step-2-generate-the-configuration-file) shows its structure: a root `<xml>` element that contains one section named after your **Product Name**.

| Element | Meaning |
|---------|---------|
| `<Version>` | The latest published version: the `ProductVersion` string of the executable that was passed to `WriteConfigFile`. |
| `<Download>` | The URL of the installer, as passed to `WriteConfigFile`. |
| `<Checksum>` | The SHA-256 checksum of the installer: 64 lowercase hexadecimal digits. |

Things to know:
- **All three elements are required.** When the section or one of its elements is missing, `CheckForUpdates` reports `Element not found.` and stops.
- **Never publish an empty `<Checksum>`.** It is accepted, but the installer is then run without any verification.
- **The checksum comparison is case-sensitive.** Keep the lowercase digits written by `WriteConfigFile`. If you ever need to calculate one yourself, use `(Get-FileHash .\MyProductSetup.msi -Algorithm SHA256).Hash.ToLower()` in PowerShell.
- **The file is written as UTF-16**, as its XML declaration says. Upload it as it is, and keep the encoding in line with the declaration if you edit it.
- **Any difference in `<Version>` counts as an update**, whether the published version is newer or not.
- **Check the file before you upload it.** `WriteConfigFile` updates an existing file in place. When it cannot download the installer, it still returns `true`: a new file then has no `<Checksum>`, and an existing file keeps the checksum of the previous release.

## API reference
Everything is declared in `genUp4win.h` and exported from `genUp4win.dll`. All strings are `std::wstring`.

### Status codes and callbacks
Every function reports what it is doing through a callback:
```cpp
typedef std::function<void(int, const std::wstring& strMessage, const int& nProgress)> fnCallback;
```

| Parameter | Description |
|-----------|-------------|
| `int` | A `GENUP4WIN_STATUS` value (see below). |
| `strMessage` | A human-readable message. Messages written by the library are localized; error texts that come from Windows or from the XML parser are reported as the system provides them. |
| `nProgress` | The download percentage (0 to 100) while an installer is being downloaded. It is `0` in every other message. |

| `GENUP4WIN_STATUS` | Value | Meaning |
|--------------------|-------|---------|
| `GENUP4WIN_ERROR` | `-1` | The operation failed or was stopped. `strMessage` tells why. |
| `GENUP4WIN_OK` | `0` | Defined, but never reported by the library. |
| `GENUP4WIN_INPROGRESS` | `1` | Progress: *Connecting...*, *Downloading...* (with the percentage) and the confirmation that the installer was started. |

- The callback is called **synchronously, on the thread that called the library**, download progress included. Keep it short, and do not touch the user interface of another thread directly from it: post a message instead (see the example below).
- If Windows cannot start the installer, the library reports *Installation failed! Please try again later!* with the status `GENUP4WIN_ERROR`, and `CheckForUpdates` returns `false`.
- `StatusCallback` is the default callback. It only writes the message to the debugger output (`OutputDebugString`), so use your own callback to show messages to your users.

### CheckForUpdates
```cpp
bool CheckForUpdates(const std::wstring& strFilePath,
                     const std::wstring& strConfigURL,
                     fnCallback callback = StatusCallback);
```
Checks whether a different version has been published and, if so, downloads, verifies and starts the installer (the steps are listed in [How does it work?](#how-does-it-work)). The temporary files are deleted again before it returns, except for the installer that was started (see [Known limitations](#known-limitations)).
- `strFilePath`: the full path of your executable. Its `ProductName` and `ProductVersion` strings identify your product and its current version.
- `strConfigURL`: the URL of the configuration file.
- **Returns** `true` when an update was downloaded, verified and handed over to Windows to run. Returns `false` when there is nothing to update, or when an error occurred (most errors are also reported through the callback).

### WriteConfigFile
```cpp
bool WriteConfigFile(const std::wstring& strFilePath,
                     const std::wstring& strDownloadURL,
                     fnCallback callback = StatusCallback);
```
Creates or updates the configuration file of your product, see [step 2](#step-2-generate-the-configuration-file).
- `strFilePath`: the full path of the executable whose `ProductName` and `ProductVersion` strings are published.
- `strDownloadURL`: the URL of the installer. It is downloaded to calculate the checksum, so it must be reachable.
- **Returns** `true` when the file was written. Returns `false` when the version information cannot be read or when an error occurs while writing (for example, an invalid product name). Remember that it also returns `true` when the installer could not be downloaded, see [The configuration file](#the-configuration-file).

### ReadConfigFile
```cpp
bool ReadConfigFile(const std::wstring& strConfigURL,
                    const std::wstring& strProductName,
                    std::wstring& strLatestVersion,
                    std::wstring& strDownloadURL,
                    std::wstring& strChecksum,
                    fnCallback ParentCallback);
```
The building block that `CheckForUpdates` uses: it downloads the configuration file to a temporary file, returns the three entries of the section named `strProductName` and deletes the temporary file again. Use it when you want your own update flow, for example to show the published version before you ask your users to update. Unlike the other functions, the callback has no default value: pass `StatusCallback` or your own function.
- **Returns** `true` when the file was downloaded and read. Returns `false` otherwise, and then the output parameters may be only partly filled.

### GetAppSettingsFilePath
```cpp
const std::wstring GetAppSettingsFilePath(const std::wstring& strFilePath,
                                          const std::wstring& strProductName);
```
Returns the path where `WriteConfigFile` writes the configuration file, which is also the file to upload: `<user profile folder>\<ProductName>.xml`. If the user profile folder cannot be determined, it is `<ProductName>.xml` in the folder of `strFilePath`. The path is also written to the debugger output.

## Integrating genUp4win into your application
1. **Build the library** with the same toolset and configuration as your program (Debug with Debug, Release with Release, `x64` with `x64`). `std::wstring` and `std::function` objects cross the DLL boundary, so the C++ runtime settings must match.
2. **Add the library to your project:** put `genUp4win.h` on the include path, add `genUp4win.lib` to the linker input and ship `genUp4win.dll` next to your executable. You do not need to define `GENUP4WIN_EXPORTS`: it is only used when the DLL itself is built.
3. **Include the header from one source file only, after `<windows.h>`.** The header is not self-contained, and it defines the default `StatusCallback` function itself.
4. **Give your executable a version resource** with the `ProductName` and `ProductVersion` strings (see [step 1](#step-1-describe-your-product)).
5. **Call `CheckForUpdates` on a worker thread,** passing the path of your own executable (not the DLL) and the URL of your configuration file.
6. **Quit your program when it returns `true`,** so that the installer can replace its files.

The following example runs the check on a worker thread and forwards the messages to the main window:
```cpp
#include <windows.h>    // must come before genUp4win.h
#include <memory>
#include "genUp4win.h"

#pragma comment(lib, "genUp4win.lib")

constexpr UINT WM_UPDATE_STATUS = WM_APP + 1;   // wParam: percentage, lParam: std::wstring* created with new
constexpr UINT WM_UPDATE_DONE = WM_APP + 2;     // wParam: 1 when an update was started

static DWORD WINAPI UpdateThread(LPVOID pParam)
{
    const HWND hwndMain = static_cast<HWND>(pParam);

    // This runs on the worker thread: only post messages to the user interface
    const auto callback = [hwndMain](int, const std::wstring& strMessage, const int& nProgress)
    {
        auto* pMessage = new std::wstring(strMessage);
        if (!PostMessage(hwndMain, WM_UPDATE_STATUS, static_cast<WPARAM>(nProgress), reinterpret_cast<LPARAM>(pMessage)))
            delete pMessage;
    };

    wchar_t szPath[MAX_PATH]{};
    GetModuleFileNameW(nullptr, szPath, MAX_PATH);

    const bool bUpdateStarted = CheckForUpdates(szPath, L"https://www.example.com/setup/MyProduct.xml", callback);
    PostMessage(hwndMain, WM_UPDATE_DONE, bUpdateStarted ? 1 : 0, 0);
    return 0;
}

// In your window procedure:
//
// case WM_COMMAND:
//     if (LOWORD(wParam) == ID_FILE_CHECK_FOR_UPDATES)
//     {
//         if (HANDLE hThread = CreateThread(nullptr, 0, UpdateThread, hWnd, 0, nullptr))
//             CloseHandle(hThread);
//         return 0;
//     }
//     break;
// case WM_UPDATE_STATUS:
// {
//     const std::unique_ptr<std::wstring> pMessage{ reinterpret_cast<std::wstring*>(lParam) };
//     // Show *pMessage and the percentage (wParam) in a status bar or a progress bar
//     return 0;
// }
// case WM_UPDATE_DONE:
//     if (wParam != 0)
//         DestroyWindow(hWnd);   // an installer was started: close the program so that it can replace the files
//     return 0;
```

If your installer is an **exe** instead of an **msi**, change `DEFAULT_EXTENSION` in `pch.h` to `_T(".exe")` and rebuild the library: the downloaded installer is saved with that extension, whatever the download URL ends with.

## Building from source
**Requirements**
- Windows, with Visual Studio 2026 and the *Desktop development with C++* workload. The projects use the `v145` platform toolset and compile as C++23 (`/std:c++latest`).
- The *C++ ATL for latest build tools* component, because the code uses `atlstr.h`.
- For the `ARM64` platform, also the *MSVC Build Tools for ARM64/ARM64EC (Latest)* and *C++ ATL for ARM64/ARM64EC (Latest MSVC)* components.
- The Windows SDK.

**Build**
1. Open `genUp4win.sln`.
2. Select a configuration (`Debug` or `Release`) and a platform (`x64`, `x86` or `ARM64`).
3. Choose **Build > Build Solution**.

Or, from a *Developer Command Prompt*:
```bat
msbuild genUp4win.sln /p:Configuration=Debug /p:Platform=x64
```

In the solution folder, `genUp4win.dll`, `genUp4win.lib` and `DemoApp.exe` are written to `x64\Debug\` or `x64\Release\` for the `x64` platform, to `ARM64\Debug\` or `ARM64\Release\` for `ARM64`, and to `Debug\` or `Release\` for `x86`.

`DemoApp` links to the library through a `#pragma comment(lib, ...)` that points to the output folder of the library, for example `../x64/Debug/genUp4win.lib`. The `genUp4win` project must therefore be built first; the solution takes care of that.

**Build with CMake**

The repository also builds with CMake 3.20 or newer (4.2 or newer for the *Visual Studio 18 2026* generator). From the repository root:
```bat
cmake -S . -B build -G "Visual Studio 18 2026" -A x64
cmake --build build --config Release
```
Use `-A Win32` for a 32-bit build and `--config Debug` for a debug build. `genUp4win.dll` and `DemoApp.exe` are written together to `build\bin\Release\` (`build\bin\Debug\` for `Debug`), and `genUp4win.lib` to `build\genUp4win\Release\`. The CMake build defines `GENUP4WIN_NO_AUTOLINK`, which turns off the `#pragma comment(lib, ...)` of `DemoApp`; the library is linked through `target_link_libraries` instead. See [CMAKE_BUILD.md](CMAKE_BUILD.md) for the other generators and for installing the result.

The repository also contains a Conan recipe (`conanfile.py`) that wraps the CMake build. The Visual Studio solution is the reference build.

## DemoApp
`DemoApp` is a minimal Win32 application that shows the whole flow:
- **At startup** it calls `WriteConfigFile` for its own executable, which writes `%USERPROFILE%\genUp4win.xml`. It also downloads the installer from the URL in `DemoApp.cpp` to calculate its checksum, so expect some network traffic and, for a moment, a temporary `GUP*.msi` file. This is for demonstration only: in your product, generate the configuration file as part of your release process instead.
- **File > Check for updates...** opens a dialog and starts a worker thread that calls `CheckForUpdates`. The callback shows each message in the dialog and writes the download percentage to the debugger output.
- A timer polls the worker thread. When an update was found and started, the dialog closes and `DemoApp` quits, so that the installer can replace the application. Otherwise the dialog stays open until you close it.

The installer URL and the configuration file URL in `DemoApp.cpp` point to the author's web server, and the product name and version are set in `DemoApp.rc`. Replace them with your own when you adapt the sample.

## Project layout
| Path | Contents |
|------|----------|
| `genUp4win.h`, `genUp4win.cpp` | The public API and its implementation. |
| `dllmain.cpp` | The DLL entry point. |
| `pch.h`, `pch.cpp`, `framework.h` | The precompiled header and common includes. `pch.h` also defines the element names of the configuration file and the default installer extension. |
| `resource.h`, `genUp4win.rc` | Resource identifiers, the status messages in 11 languages and the version information of the DLL. |
| `AppSettings.h`, `VersionInfo.h`, `VersionInfo.cpp` | PJ Naughter's XML settings and version resource classes. |
| `SHA256.h`, `SHA256.cpp` | The SHA-256 implementation. |
| `genUp4win.sln`, `genUp4win.vcxproj` | The Visual Studio solution and the library project. |
| `DemoApp/` | The sample application: sources, resources and project files. |
| `CMakeLists.txt`, `genUp4win/CMakeLists.txt`, `DemoApp/CMakeLists.txt`, `conanfile.py`, `build.bat` | The CMake and Conan files, see [CMAKE_BUILD.md](CMAKE_BUILD.md). `build.bat` is a helper script, written by the root `CMakeLists.txt`, that configures and builds the Release configuration. |
| `ProductVersion.png` | The screenshot used in this README. |
| `LICENSE`, `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SECURITY.md`, `AGENTS.md` | The license, and the project and contributor documentation. |

## Security considerations
*genUp4win* downloads software and runs it, so treat your update channel with care:
- **Use https** for both the configuration file and the installer.
- **The checksum is only as trustworthy as the configuration file.** The installer location and its checksum both come from that file: anyone who can change it can point `<Download>` at another installer and publish the matching checksum. Host the configuration file and the installer on infrastructure that you trust, and protect them from unauthorized modification.
- **Never publish an empty `<Checksum>`.** It switches the verification off.
- *genUp4win* does **not** check the digital signature (Authenticode) of the installer. Sign your installers so that Windows can show who published them.
- Review the dependencies and the third-party components that you ship on a regular basis.

To report a vulnerability, follow [SECURITY.md](SECURITY.md): do not open a public issue, use a private GitHub security advisory instead.

## Known limitations
- **A different version is an update.** The published `Version` and the local `ProductVersion` are compared as text, and any difference starts an update, newer or not. Keep the published version in step with your latest release.
- **The installer is saved as an msi.** The downloaded installer gets the extension defined by `DEFAULT_EXTENSION` in `pch.h` (`.msi`), whatever the download URL ends with. See [Integrating genUp4win into your application](#integrating-genup4win-into-your-application) for **exe** installers.
- **The functions block.** They return only when they have finished, download included, and they call your callback on the calling thread. Use a worker thread in programs with a user interface.
- **COM must not be multithreaded on the calling thread.** The functions call `CoInitialize` (apartment-threaded) and never `CoUninitialize`. A thread that has already initialized COM as multithreaded fails with `Cannot change thread mode after it is set.`
- **The installer that was started stays in the temporary folder for a while.** The library deletes its temporary files (the `GUP*.tmp` placeholders and the downloaded `GUP*.xml` and `GUP*.msi` files) as soon as it has used them, also when an error occurs. The one exception is the installer that `CheckForUpdates` has started: your program has to quit, and Windows Installer still needs that file. The next call of any function of the library deletes it, together with the files that older versions left behind, once it is no longer in use and has not been touched for about an hour. Only files named like `GUP` and up to four hexadecimal digits, with the extension `.tmp` (empty), `.xml` or `.msi`, are ever considered. The configuration file that `WriteConfigFile` writes to your user profile folder is not a temporary file, so the library leaves it alone.
- **The header must be included once.** `genUp4win.h` needs `<windows.h>` before it, and it defines `StatusCallback` in the header itself: including it from two source files of the same program gives a duplicate symbol error.

## Troubleshooting
Messages are quoted in English. The messages of the library itself (such as *Connecting...* or *SHA256 checksum mismatch!*) follow the interface language of the user, and texts that come from Windows or from the XML parser may be shown in the language of the system.

| Symptom | Cause and remedy |
|---------|------------------|
| Nothing happens, and only *Connecting...* is reported | The published `Version` is equal to the local `ProductVersion`: there is nothing to update. If not even *Connecting...* is reported, the executable that you passed has no readable version resource. |
| `Element not found.` | The configuration file has no section named after your **Product Name**, or the section lacks one of `Version`, `Download` and `Checksum`. |
| `The system cannot locate the resource specified.` (or another Windows error text) | The URL could not be downloaded. Check the address and the connection, and make sure that the file is uploaded. |
| `SHA256 checksum mismatch!` | The downloaded installer is not the one that the checksum was calculated for, or the published checksum is not in lowercase. Upload the final installer first, then generate the configuration file again. |
| `Installation failed! Please try again later!` | The installer was downloaded and verified, but Windows could not start it: for example, the user cancelled the elevation prompt, or security software or a policy blocked the file. `CheckForUpdates` returns `false` (the message is reported with the status `GENUP4WIN_ERROR`), so your program keeps running. |
| `This name may not contain the ' ' character` or `This name may not begin with the '9' character` | The **Product Name** is not a valid XML element name. Remove the spaces and any leading digit. |
| `Cannot change thread mode after it is set.` | The calling thread initialized COM as multithreaded. Call the function from a thread that did not, for example one created with `CreateThread`. |
| `WriteConfigFile` returns `true`, but `<Checksum>` is missing or belongs to an older release | The installer could not be downloaded from the URL. Fix the URL, make sure that the installer is uploaded, and run `WriteConfigFile` again. |
| No messages are visible | The default callback only writes to the debugger output. Pass your own callback, or watch the Visual Studio *Output* window or DebugView. |
| Compile error `C3861` for `UNREFERENCED_PARAMETER` or `OutputDebugString` | Include `<windows.h>` before `genUp4win.h`. |
| Link error `LNK2005`: `StatusCallback` is already defined | `genUp4win.h` is included from more than one source file of your program. Include it from one source file only. |
| Crashes, or errors about mismatched runtime settings | Build your program with the same toolset and configuration as the DLL. |

## Third-party components and license
*genUp4win* is released under the [MIT License](LICENSE), copyright (c) 2024-2026 Stefan-Mihai MOGA.

It includes the following third-party source files, which keep their own terms:

| Component | Files | Terms |
|-----------|-------|-------|
| `AppSettings` and `VersionInfo` by PJ Naughter (www.naughter.com) | `AppSettings.h`, `VersionInfo.h`, `VersionInfo.cpp` | The source code may be included in any product (commercial, shareware, freeware or otherwise) that is released in binary form. It may be modified, except for the copyright details at the top of each module. To distribute source code with your application, you may only distribute versions released by the author. See the header of each file. |
| `SHA256` by Jérémy Lambert (SystemGlitch) | `SHA256.h`, `SHA256.cpp` | MIT License, see the header of each file. |

## Contributing
Contributions are welcome. Be mindful of our [Contribution Rules](https://github.com/mihaimoga/genUp4win/blob/main/CONTRIBUTING.md) to increase the likelihood of your contribution getting accepted. Please also follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## To whom should you say "thank you"?
stefan-mihai[at]moga[dot]doctor
