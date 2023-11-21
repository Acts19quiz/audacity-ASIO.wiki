# Tenacity: Detailed build instructions (Windows only)

**(tl;dr: If you want to skip the history lesson and just get right to it, go to [#prerequisites](#prerequisites).)**

The build instructions for Tenacity with ASIO are similar to Audacity, but differs in some very important aspects, many of which remain undocumented outside of this Wiki.

The entire timeline of ASIO compatibility with Tenacity is rather muddy.

1. [August 2021](https://github.com/tenacityteam/tenacity-legacy/pull/492#issuecomment-903337215): Tenacity got ASIO integration.
2. [January 2023](https://lists.sr.ht/~tenacity/tenacity-discuss/%3C003901d930e8%24cebed8a0%246c3c89e0%24%40comcast.net%3E): Tenacity did not support ASIO integration (it lost it?).
3. [February 2023](https://codeberg.org/tenacityteam/tenacity/issues/145): Tenacity got ASIO integration (it got it back again?).

Making things even muddier is the fact that Tenacity substantially changed how ASIO is meant to be handled. While Audacity's ASIO build steps are more or less the same from 2021 to now, Tenacity moved it over to the [PortAudio](https://www.portaudio.com/) third-party library. This made the Audacity build steps useless, and required an entirely new way to build PortAudio—which is yet the more difficult because PortAudio is built automatically as part of the Tenacity build process with [Microsoft's vcpkg utility](https://github.com/microsoft/vcpkg). This further complicates both the process of modifying and building PortAudio manually, as well as any guides out there that happen to address building ASIO into PortAudio.

Exampling the absence of documentation: PortAudio's [official guide](https://www.portaudio.com/docs/v19-doxydocs/compile_windows_asio_msvc.html) is from 2010, out of date (the CMake flags have changed since then), and bears little relevancy to both Visual Studio today and how Tenacity handles PortAudio and ASIO. Microsoft's [official vcpkg documentation](https://github.com/microsoft/vcpkg/blob/2023.10.19/ports/portaudio/portfile.cmake) (copied [by Tenacity](https://codeberg.org/tenacityteam/vcpkg/src/commit/4db549d1960563b4999b70303dd58d97ff55d5c3/ports/portaudio/portfile.cmake)) refers to auto-building ASIO support into PortAudio by merely placing the ASIO folder into a "sister folder" of PortAudio. However, it refers to a non-existent folder and doesn't say what to name the ASIO SDK folder (since whatever compiler you use isn't going to be able to find a folder with an arbitrary name like `asiosdk_2.3.3_2019-06-14`).

With conflicting information and [a lack of documentation and demonstrated steps on how to actually do it](https://codeberg.org/tenacityteam/tenacity/issues/145#issuecomment-835400) (as demonstrated [here](https://tenacityaudio.org/docs/_content/ASIO.html)), it's incumbent upon me to provide these build steps (that I had to discover myself through trial-and-error) so that they exist somewhere on the internet.

## Prerequisites

* Have a Windows operating system ([ASIO support is Windows-only](https://www.bluskysoftware.com/audacity/asio-and-audacity/)). Windows 10 64-bit is the minimum for [Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/releases/2022/system-requirements).
  * NOTE: Despite Microsoft's misguided warning that Visual Studio doesn't support Windows 10 Enterprise LTSC, Visual Studio 2022 will work just fine on it.
* Install [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/) (2022 or later—2019 may have worked early in Tenacity's development, but no longer). There are two additional component you need to select during installation.
  * After downloading but before clicking "Install", make sure to scroll down in the "Workloads" window and check "Desktop development with C++".
  * You also need to go into "Individual components", and search for "Git for Windows". Click that to install it.
    * You can skip this step if you've previously installed [Git](https://gitforwindows.org/).
* The [ASIO SDK](https://www.steinberg.net/asiosdk).

## Instructions

### Getting Started

1. Start "Git Bash" (it should be a newly installed program and show up in a taskbar search).
2. We'll now be downloading Tenacity. Decide on a place where you want it to be installed, ideally on a SSD. For the purposes of this guide, we'll be using `C:\Code`.
3. Execute the following sequence of commands:
   1. `cd "C:/Code"`
   2. `git clone --recurse-submodules https://codeberg.org/tenacityteam/tenacity`
   3. `cd tenacity`
   4. `git checkout $(git describe --tags $(git rev-list --tags --max-count=1))`
4. Extract the content of the ASIO SDK .zip file (presently `asiosdk_2.3.3_2019-06-14.zip`; substitute a new file name here and elsewhere if Steinberg updates it) into wherever you're putting everything else. If you're using Windows Explorer to do this, make sure to delete `\asiosdk_2.3.3_2019-06-14` from the destination. If you're using 7-zip or similar, select "Extract Here".<br/>![Audacity_05](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/bdf435b2-6f9f-46b2-9862-64a4e86dd176)

### More Setup

1. On your keyboard, press `⊞ + R` to bring up the "Run" program.
2. Type (or copy/paste) `explorer shell:::{BB06C0E4-D293-4f75-8A90-CB05B6477EEE}`.
3. Go to "Advanced system settings", then "Environment Variables...".
4. In the lower "System variables" field, Click "New...".
5. "Variable name:" should be `ASIOSDK_DIR`, and "Variable value:" should be `C:\Code\asiosdk_2.3.3_2019-06-14`. Click "OK".<br/>![Audacity_07](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/be7edb77-8c8d-46c3-a249-36a2f5a705d3)

### Building Tenacity

1. Start Visual Studio. This time, if presented with the same welcome screen as before, select "Continue without code" instead of "Open a project or solution". From here, go to "File>Open>CMake...".
2. Navigate to and open `C:\Code\audacity-ASIO\CMakeLists.txt`.
3. On the top toolbar, go to "Project>Cancel CMake Cache Generation".
4. Close the "What's New?" tab next to "CMakeLists.txt". We don't need it anymore.
4. Unfortunately, we need to make a few changes in the code to rectify them. There's no point on waiting for the console to finish, so just go directly to the right hand search bar under "Solution Explorer", then search for "LabelGlyphHandle.cpp". Click on the result to bring up the file.
5. Change the highlighted line as follows:
   1. `#include "../../../images/Cursors.h"`
   2. `#include "../../../../images/Cursors.h"`
6. Search again for "WaveClipTrimHandle.cpp" and open it. Make the following substitution:
   1. `#include "../../../images/Cursors.h"`
   2. `#include "../../../../../images/Cursors.h"`
7. Search for "portfile.cmake". We'll have to be careful here since there are multiple files with this name. The one we want is in "vcpkg>overlay>ports>portaudio>portfile.cmake". This time, we'll be adding a line as shown below:
   * `	-DPA_USE_ASIO=ON`
8. Continue down the search results until you get to "vcpkg>ports>soundtouch>portfile.cmake". You'll have to scroll pretty far down. Make the following substitution (the below lines are single lines of text):
   1. `    SHA512 c9d110b06cafb79968c94c4d206360b9ea9673d63eaf1470b097a39acf18b5b9cd53759f2656ff8963c6eee6a36fecdf1ea9aa7dc014fbf8bbee0dcfb8e4e438`
   2. `    SHA512 016717c9539acf8f59b74dc1e70a4ffe628f923db2d23a7d71d9544a6b23b5aa602d2cf3f18f990647d996b2ab46e53756e4eddee9e2e6539e1704e8fa5f3519`
9. [X]On the top bar that says `C++ IntelliSense information will refresh after gathering information from CMake. Cancel - Settings`, click "Cancel". You can also do this by going to "Project>Cancel CMake Cache Generation".
10. [X]Now the top bar should say `C++ IntelliSense information may be out of date, generate the CMake cache to refresh. Generate Settings`. Click "Generate", or go to "Project>Configure Cache".
11. Go to "CMake Overview Pages" on the list of tabs then click "Open CMake Settings Editor", or "Project>CMake Settings".
12. We need to cancel the CMake generation again. Go to "Project>Cancel CMake Cache Generation".
12. On the CMake Settings (`CMakeSettings.json`) screen, click the green + under "Configurations". Select "x86-Release" if you want to make a 32-bit version, or "x64-Release" if you want a 64-bit version. For the purposes of this guide, we'll be doing 64-bit.
13. Scroll to the bottom, and select "Show advanced settings".
14. Change "CMake generator:" to "Visual Studio 17 2022" (if using VS2022), or whatever is applicable.
15. Scroll to the top, and change "Configuration type:" to "Release".
16. Scroll back down, and under "CMake variables and cache", click "Save and generate CMake cache to load variables".
