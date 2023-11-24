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

* Have a Windows operating system ([ASIO support is Windows-only](https://www.bluskysoftware.com/audacity/asio-and-audacity/)). Window 7 SP1 is the minimum for [Visual Studio 2019](https://learn.microsoft.com/en-us/visualstudio/releases/2019/system-requirements), and Windows 10 64-bit is the minimum for [Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/releases/2022/system-requirements).
  * NOTE: Despite Microsoft's misguided warning that Visual Studio doesn't support Windows 10 Enterprise LTSC, Visual Studio 2022 will work just fine on it.
* Install [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/) (2019 or later). There are four additional component you need to select during installation (see below for IMPORTANT).
  * IMPORTANT: After downloading but before clicking "Install", make sure to scroll down in the "Workloads" window and check "Desktop development with C++".<br/>![Audacity_00](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/f25ea559-95d5-4c30-a291-b20781cf100d)
  * IMPORTANT: You also need to go into "Individual components", and search for "Git for Windows". Click that to install it.
    * You can skip this step if you've previously installed [Git](https://gitforwindows.org/).
  * IMPORTANT: "Python 3" is needed from "Individual components", as well. Search for it and select whichever one is the highest version number and matches your operating system architecture ("32-bit" or "64-bit").
    * You can skip this step if you've previously installed [Python 3](https://www.python.org/downloads/). However, you need to check "Add python.exe to PATH" during installation (why this isn't the default for a development language is anyone's guess).
    * If you don't know what system architecture is, go to Windows Search and search for "About your PC". Whatever number your "System type" is, that's what you need.<br/>![Audacity_03](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/a93fc7c8-94f6-400a-9b84-1db3b61c521d)
  * IMPORTANT: Search for "C++ MFC for latest". You can select either "C++ MFC for latest v### build tools with Spectre Mitigations (x86 & x64)" (recommended) or "C++ MFC for latest v### build tools (x86 & x64)".
    * This will automatically select "C++ ATL". You also need it, so let it stay.<br/>![Tenacity_00](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/3d1a987e-159a-4d7d-a1d0-2486e0add1cc)
  * When you're done, go to the bottom right corner and click "Install".
* The [ASIO SDK](https://www.steinberg.net/asiosdk).

## Instructions

### Getting Started

1. Start "Git Bash" (it should be a newly installed program and show up in a taskbar search).
2. We'll now be downloading Tenacity. Decide on a place where you want it to be installed, ideally on a SSD. For the purposes of this guide, we'll be using `C:\Code`.
3. Execute the following sequence of commands (let each command finish operating, i.e. the green text shows up, before inputting the next):<br/>![Tenacity_01](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/427e72c8-454b-4919-9783-2708af4f7cc0)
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
3. On the top toolbar, go to "Project>Cancel CMake Cache Generation". The bottom console should say `1> CMake generation canceled.`.
4. Unfortunately, we need to make a few changes in the code to rectify them. We need to search the program for "LabelGlyphHandle.cpp". Click on the result to bring up the file.<br/>![Tenacity_02](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/4d12d430-367e-43d9-991d-2a6cbeaa0866)
5. Change the highlighted line as follows:
   1. `#include "../../../images/Cursors.h"`
   2. `#include "../../../../images/Cursors.h"`
6. Search again for "WaveClipTrimHandle.cpp" and open it. Make the following substitution:
   1. `#include "../../../images/Cursors.h"`
   2. `#include "../../../../../images/Cursors.h"`
7. Search for "portfile.cmake". We'll have to be careful here since there are multiple files with this name. The one we want is in "vcpkg>overlay>ports>portaudio>portfile.cmake". This time, we'll be adding a line as shown below:
   * `	-DPA_USE_ASIO=ON`<br/>![Tenacity_03](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/bf938e3e-aa87-4824-8f8b-020d99e2a61a)
8. If you're using Visual Studio 2019, search for "vcpkg\ports\soundtouch\portfile.cmake". If you're using Visual Studio 2022, continue down the prior search's results under "Solution Explorer" until you get to "vcpkg>ports>soundtouch>portfile.cmake". You'll have to scroll pretty far down. Make the following substitution (the below lines are single lines of text):<br/>![Tenacity_04](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/120b96c7-e21d-48a9-8513-1822f265ffa2)
   1. `    SHA512 c9d110b06cafb79968c94c4d206360b9ea9673d63eaf1470b097a39acf18b5b9cd53759f2656ff8963c6eee6a36fecdf1ea9aa7dc014fbf8bbee0dcfb8e4e438`
   2. `    SHA512 016717c9539acf8f59b74dc1e70a4ffe628f923db2d23a7d71d9544a6b23b5aa602d2cf3f18f990647d996b2ab46e53756e4eddee9e2e6539e1704e8fa5f3519`
9. Go to "CMake Overview Pages" on the list of tabs then click "Open CMake Settings Editor" (or alternatively click "Project>CMake Settings" on the toolbar).<br/>![Tenacity_05](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/52f9a3f7-9347-465c-babf-ce5236a585e0)
10. On the CMake Settings (`CMakeSettings.json`) screen, click the green + under "Configurations". Select "x86-Release" if you want to make a 32-bit version, or "x64-Release" if you want a 64-bit version. For the purposes of this guide, we'll be doing 64-bit.<br/>![Audacity_09](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/6feedffe-5518-4556-bf24-1ecd4bd7fb45)
11. Scroll to the bottom, and select "Show advanced settings".
12. Change "CMake generator:" to "Visual Studio 16 2019" (if using VS2019), "Visual Studio 17 2022" (if using VS2022), or whatever is applicable. If you're building a 64-bit version, make sure to select the "Win64" variant.
13. Scroll to the top, and change "Configuration type:" to "Release".
14. Save all of your changes by clicking the <sub>🖪</sub><sup>🖪</sup> icon in the toolbar, or pressing `Ctrl + Shift + S` on your keyboard.
15. Change the build type from `x64-Debug` to `x64-Release`/`x86-Release` (as shown in the below screenshot).<br/>![Tenacity_05](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/55407597-7063-49af-b7ba-924507bd7613)
16. Wait for the bottom console to finish. The final line should be `1> CMake generation finished.`. If the ![CMake_icon](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/341b3ffd-c858-49ea-bf0c-34cca09fe78e) icon in the bottom-left corner is still animated, that means it's still working.
    * If you're coming over from building Audacity, the CMake generation will take a lot more time in Tenacity than in Audacity. The reason for this is more sub-programs that are automatically downloaded and built (i.e., wxWidgets, which is why you don't have to download and build it yourself).
17. Go to "Build>Build All" (or Ctrl + Shift + B).
18. Wait for the console to finish. It might take a few minutes (if the ![Visual_Studio_Compiling](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/f4527409-4571-4031-98a5-1f6c97ebfea6) icon is on the bottom info bar, wait and give it more time). If all goes well, it should end with:<br/>`Build All succeeded.`
19. If you close Visual Studio and it asks if you want to save `Tenacity.sln`, click "No".

### OPTIONAL: Building the Installer

1. Download and install [Inno Setup 6](https://jrsoftware.org/isdl.php).
2. Copy the `Release` folder from `C:\Code\tenacity\out\build\x64-Release\bin` to `C:\Code\tenacity\win\Inno_Setup_Wizard`.
3. Launch Inno Setup.
4. Select "Open an existing script file". Open the `C:\Code\tenacity\win\Inno_Setup_Wizard` directory. In the lower-right corner of the "Open" dialogue box, you should see a drop-down menu that says "Inno Setup Scripts (*.iss)". Click that and select "All Files".
5. Select and open `tenacity.iss.in`.
6. Unfortunately, we need to change more lines here since this is still a work in progress file that (over two years after splitting from Audacity) still hasn't been fully converted.
7. Select "Build>Compile".

## Using Tenacity-ASIO

Congratulations, you have now built Tenacity with ASIO support (and labeling)! Welcome to your (possibly first) foray into the world of programming and building software. It isn't as easy as it's made out to be. There are several undocumented idiosyncrasies that aren't in any steps or guides that will absolutely cause build failures, and you have to solve them on your own with experimentation—but that's why this guide exists.

Navigate to `C:\Code\tenacity\out\build\x64-Release\bin\Release` (substitute `x86` for `x64` if you built the 32-bit version) to see the fruits of your labour. For a simple solution, you can just copy "Tenacity.exe" into your current Audacity program directory, or you can also run it out of where it was built. To take advantage of ASIO features, you'll need one of two things:

* [ASIO4ALL](https://asio4all.org/). You can install this without an ASIO-compatible audio interface or mixer just to verify that the ASIO functionality actually made it in your build. You can change your audio driver to "ASIO" from "MME", "Windows DirectSound", or "Windows WASAPI".<br/>![Audacity_11](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/7193d60e-6318-415e-8da3-f9fdad098318)
* An [ASIO-compatible audio interface/mixer](https://forum.audacityteam.org/t/easy-way-for-audacity-to-use-asio/31446). If you have one, you don't need ASIO4ALL (and probably shouldn't install it).
  * Note that if you go this route but don't have ASIO4ALL installed, ASIO won't be available as an option within Tenacity until you actually connect your interface to your PC via USB and turn it on.

If you followed the optional instructions to build the installer with Inno Setup 6, you can find its output in `C:\Code\tenacity\win\Inno_Setup_Wizard\Output`.