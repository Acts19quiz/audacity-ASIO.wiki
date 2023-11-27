# Audacity: Detailed build instructions (Windows only)

**(tl;dr: If you want to skip the history lesson and just get right to it, go to [#prerequisites](#prerequisites).)**

Yes, I am aware that Audacity has an official Wiki (well, _had_, as the Wiki was removed entirely and https://wiki.audacityteam.org/ now redirects to https://support.audacityteam.org/troubleshooting/missing-features#audacity-wiki – oops!) both with normal build instructions, as well as instructions on how to make a build with ASIO support. As a matter of fact, there are several such Wikis and/or build pages, with inconsistent information, missing steps, and builds that fail despite following everything step-by-step.

This is why this is here, to boil everything down and list step-by-step everything I had to do exactly to the letter. I hope this will be useful, as no such guide to this date is constructed this way. This is all of the information I gleamed from untangling the several different guides Audacity has put out, as well as information I had to learn on my own.

Official instructions for building Audacity (3.0.2) could formerly be found at the following differing locations:

* https://github.com/audacity/audacity/blob/Audacity-3.0.2/win/build.txt
* [https://www.audacityteam.org/download/source/](https://web.archive.org/web/20210725052027/https://www.audacityteam.org/download/source/)
  * While it seems normal as of this date, at least back then, Audacity required a customized version of the wxWidgets library to work, but [earlier versions of this page](https://web.archive.org/web/20181226023333/https://www.audacityteam.org/download/source/) left that detail out, leading to build failures for unknown causes.
* [https://wiki.audacityteam.org/wiki/Developing_On_Windows](http://web.archive.org/web/20210507011822/https://wiki.audacityteam.org/wiki/Developing_On_Windows)
  * For a period of time, Audacity actually had two different build instruction pages for Windows on the same Wiki. By 3.0.2's release, the original one was mercifully blanked. However, before then, [both pages were kept up](http://web.archive.org/web/20221112204414/https://wiki.audacityteam.org/w/index.php?title=Developing_On_Windows&oldid=36649), with this one being the older one. Included was outdated information, such as Visual Studio 2013 being required (when at that time, [2017 or later](https://github.com/audacity/audacity/blob/Audacity-2.3.0/win/build.txt) was mandatory), as well as (again) the lack of instructions regarding using Audacity's customized version of wxWidgets.
* [https://wiki.audacityteam.org/wiki/Building_On_Windows](http://web.archive.org/web/20210507011232/https://wiki.audacityteam.org/wiki/Building_On_Windows)
  * The second Windows instruction page on the official Wiki. While this page had more up-to-date information, it does question why a second page was created in the first place (with two differing set of instructions) when merely updating the first page would have prevented having conflicting instructions.
* https://github.com/audacity/audacity/blob/ba90a562c2d7fe10e8b6596803e5811189bdd1c8/BUILDING.md
  * BUILDING.md has an entirely different process from build.txt, and what's featured elsewhere in period material. I've tested this out on Visual Studio 2019. While it does work (and makes project management cleaner from a development standpoint), for the purposes of this guide intended solely for a non-programmer trying to get ASIO support, we'll be basing our instructions on the simpler build.txt instructions. That way, you don't have to download yet another program ([CMake](https://cmake.org/download/)) and figure out how to configure it, as well.

Period release information for Audacity 3.0.2 can (or could) be found here:

* [https://www.audacityteam.org/download/windows/](https://web.archive.org/web/20210725054630/https://www.audacityteam.org/download/windows/)
* [https://www.audacityteam.org/audacity-3-0-2-released/](https://web.archive.org/web/20230720152554/https://www.audacityteam.org/audacity-3-0-2-released/)
* [https://wiki.audacityteam.org/wiki/Release_Notes_3.0.2](https://web.archive.org/web/20221123144758/https://wiki.audacityteam.org/wiki/Release_Notes_3.0.2)
* https://github.com/audacity/audacity/releases/tag/Audacity-3.0.2

## Prerequisites

* Have a Windows operating system ([ASIO support is Windows-only](https://www.bluskysoftware.com/audacity/asio-and-audacity/)). Window 7 SP1 is the minimum for [Visual Studio 2019](https://learn.microsoft.com/en-us/visualstudio/releases/2019/system-requirements), and Windows 10 64-bit is the minimum for [Visual Studio 2022](https://learn.microsoft.com/en-us/visualstudio/releases/2022/system-requirements).
  * NOTE: Microsoft says Visual Studio doesn't support Windows 10 Enterprise LTSC, but this is false information. [Windows 10 LTSC](https://www.reddit.com/r/sysadmin/comments/afvw2k/windows_10_ltsc_licensing/) ([formerly LTSB](https://www.thurrott.com/forums/microsoft/windows/thread/ltsc-2018-evaluation-is-out)) provides [more user](https://jtm.gg/why-ltsc-is-a-good-choice/) and [data privacy control](https://tinyapps.org/blog/201811300700_windows_10_ltsc.html) than 10 Home, Pro, or even regular Enterprise. Microsoft has a vested business interest (collecting large amounts of telemetry, pushing obstructive ads for pay-to-win mobile games, etc.) in the vast majority of people not using it. It exists to satisfy the demands of enterprise businesses that might take their money elsewhere if their requests and business needs aren't met. It's perfectly suitable (and preferable, if you know where to get it…) for home use, including building (and using) Audacity.
* Install [Microsoft Visual Studio Community Edition](https://visualstudio.microsoft.com/) (2019 or later). There are three additional component you need to select during installation (see below for IMPORTANT).
  * IMPORTANT: After downloading but before clicking "Install", make sure to scroll down in the "Workloads" window and check "Desktop development with C++".<br/>![Audacity_00](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/f25ea559-95d5-4c30-a291-b20781cf100d)
  * IMPORTANT: You also need to go into "Individual components", and search for "Git for Windows". Click that to install it.
    * You can skip this step if you've previously installed [Git](https://gitforwindows.org/).
  * IMPORTANT: "Python 3" is needed from "Individual components", as well. Search for it and select whichever one is the highest version number and matches your operating system architecture ("32-bit" or "64-bit").<br/>![Audacity_02](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/232bb44b-c1b3-4e5c-a593-d240d0d605df)
    * You can skip this step if you've previously installed [Python 3](https://www.python.org/downloads/). However, you need to check "Add python.exe to PATH" during installation (why this isn't the default for a development language is anyone's guess).
    * If you don't know what system architecture is, go to Windows Search and search for "About your PC". Whatever number your "System type" is, that's what you need.<br/>![Audacity_03](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/a93fc7c8-94f6-400a-9b84-1db3b61c521d)
  * When you're done, go to the bottom right corner and click "Install".
* The [ASIO SDK](https://www.steinberg.net/asiosdk).

## Instructions

### Getting Started

1. Start "Git Bash" (it should be a newly installed program and show up in a taskbar search).
2. We'll now be downloading wxWidgets-Audacity and Audacity. Decide on a place where you want these things to be installed, ideally on a SSD. For the purposes of this guide, we'll be using `C:\Code`.
3. Execute the following sequence of commands (let each command finish operating, i.e. the green text shows up, before inputting the next):
   1. `cd "C:/Code"` (substitute this directory for whatever directory you've set aside for these downloads)
   2. `git clone --depth 1 --branch v3.1.3-audacity --recurse-submodules https://github.com/audacity/wxwidgets`<br/>![Visual_Studio_004](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/c68cafaa-0125-42fd-ad1f-b4c4bcc50697)
   3. `git clone --depth 1 https://github.com/Acts19quiz/audacity-ASIO`
4. Extract the content of the ASIO SDK .zip file (presently `asiosdk_2.3.3_2019-06-14.zip`; substitute a new file name here and elsewhere if Steinberg updates it) into wherever you're putting everything else. If you're using Windows Explorer to do this, make sure to delete `\asiosdk_2.3.3_2019-06-14` from the destination. If you're using 7-zip or similar, select "Extract Here".<br/>![Audacity_05](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/bdf435b2-6f9f-46b2-9862-64a4e86dd176)

### Building wxWidgets-Audacity

1. Start Visual Studio.
2. Click "Open a project or solution".
3. Select `C:\Code\wxwidgets\build\msw\wx_vc16.sln`, or `wx_vc16.sln` wherever you extracted the wxWidgets-Audacity source.
4. Change the build type from "Debug" to "DLL Release".<br/>![Audacity_06](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/9044c3ce-119a-4171-8127-ad301b73f593)
   * OPTIONAL: If you want to build a 64-bit version of Audacity-ASIO, change the build type from `Win32` to `x64`. It's set by default to build a 32-bit version of the wxWidgets DLLs.
5. Select "Build>Build Solution".
   * If everything goes well, the final line in the bottom console should be:<br/>`========== Build: 24 succeeded, 0 failed, 0 up-to-date, 0 skipped ==========`.

### More Setup

1. On your keyboard, press `⊞ + R` to bring up the "Run" program.
2. Type (or copy/paste) `explorer shell:::{BB06C0E4-D293-4f75-8A90-CB05B6477EEE}`.
3. Go to "Advanced system settings", then "Environment Variables...".
4. In the lower "System variables" field, Click "New...".
5. "Variable name:" should be `ASIOSDK_DIR`, and "Variable value:" should be `C:\Code\asiosdk_2.3.3_2019-06-14`. Click "OK".<br/>![Audacity_07](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/be7edb77-8c8d-46c3-a249-36a2f5a705d3)
6. Repeat the process, this time with `WXWIN` and `C:\Code\wxwidgets`.

### Building Audacity

1. Start Visual Studio. This time, if presented with the same welcome screen as before, select "Continue without code" instead of "Open a project or solution". From here, go to "File>Open>CMake...".
2. Navigate to and open `C:\Code\audacity-ASIO\CMakeLists.txt`.
3. When the "CMake in Visual Studio" page loads, click "Open the CMake Settings Editor".<br/>![Audacity_08](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/f7464ed4-c80b-4065-b04c-987178a50b09)
   * If the "CMake in Visual Studio" page doesn't load for whatever reason, continue by going to the top Visual Studio toolbar and clicking "Project>CMake Settings".
4. On the CMake Settings (`CMakeSettings.json`) screen, click the green + under "Configurations", then select either "x86-Release" for a 32-bit build, or "x64-Release" for a 64-bit build.<br/>![Audacity_09](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/6feedffe-5518-4556-bf24-1ecd4bd7fb45)
5. Scroll to the bottom, and select "Show advanced settings".
6. Change "CMake generator:" to "Visual Studio 16 2019" (if using VS2019), "Visual Studio 17 2022" (if using VS2022), or whatever is applicable. If you're building a 64-bit version, make sure to select the "Win64" variant.
7. Scroll to the top, and change "Configuration type:" to "Release".
8. Click "Edit JSON". When it asks if you want to save changes, click "Save".
9. You should see something that looks like this:
```
{
    "configurations": [
        {
            "name": "x64-Debug",
            "generator": "Ninja",
            "configurationType": "Debug",
            "inheritEnvironments": [ "msvc_x64_x64" ],
            "buildRoot": "${projectDir}\\out\\build\\${name}",
            "installRoot": "${projectDir}\\out\\install\\${name}",
            "cmakeCommandArgs": "",
            "buildCommandArgs": "",
            "ctestCommandArgs": ""
        },
        {
            "name": "x86-Release",
            "generator": "Visual Studio 16 2019",
            "configurationType": "Release",
            "buildRoot": "${projectDir}\\out\\build\\${name}",
            "installRoot": "${projectDir}\\out\\install\\${name}",
            "cmakeCommandArgs": "",
            "buildCommandArgs": "",
            "ctestCommandArgs": "",
            "inheritEnvironments": [ "msvc_x86" ],
            "variables": []
        }
    ]
}
```
10. Make the following change by copying the "variables" section and pasting it into your current `CMakeSettings.json` like so:
```
{
    "configurations": [
        {
            "name": "x64-Debug",
            "generator": "Ninja",
            "configurationType": "Debug",
            "inheritEnvironments": [ "msvc_x64_x64" ],
            "buildRoot": "${projectDir}\\out\\build\\${name}",
            "installRoot": "${projectDir}\\out\\install\\${name}",
            "cmakeCommandArgs": "",
            "buildCommandArgs": "",
            "ctestCommandArgs": ""
        },
        {
            "name": "x86-Release",
            "generator": "Visual Studio 16 2019",
            "configurationType": "Release",
            "buildRoot": "${projectDir}\\out\\build\\${name}",
            "installRoot": "${projectDir}\\out\\install\\${name}",
            "cmakeCommandArgs": "",
            "buildCommandArgs": "",
            "ctestCommandArgs": "",
            "inheritEnvironments": [ "msvc_x86" ],
            "variables": [
                {
                    "name": "audacity_has_asio_support",
                    "value": "true",
                    "type": "BOOL"
                }
            ]
        }
    ]
}
```
11. Change the build type from "x64-Debug" to "x86-Release" (for 32-bit) or "x64-Release" (for 64-bit).<br/>![Audacity_10](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/7bbd8a48-c60c-4073-bbe9-1d1d7d6f544c)
    * If "x64-Debug" is the only option, let the console finish until it says `CMake Error` with a red X (this step addresses this error). "x86-Release" or "x64-Release" should be an option at that point.
12. Wait for the console to finish with `1> CMake generation finished.`.
13. Click "Build>Build All".
14. Wait for the console to finish. It might take a few minutes (if the ![Visual_Studio_Compiling](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/f4527409-4571-4031-98a5-1f6c97ebfea6) icon is on the bottom info bar, wait and give it more time). If all goes well, it should end with:<br/>`Build All succeeded.`
15. If you close Visual Studio and it asks if you want to save `Audacity.sln`, click "No".

### OPTIONAL: Building the Installer

NOTE: This is not possible for a 64-bit version of Audacity-ASIO. While [you can build a 64-bit version](https://forum.audacityteam.org/t/is-there-available-audacity-64-bit/49444/4) of Audacity itself, Team Audacity didn't plan or intend for it, so as a result, the installer creation scripts don't expect or allow it.

1. Download and install [Inno Setup 6](https://jrsoftware.org/isdl.php).
2. Inno Setup needs more language files. For your convenience, you can download [this ZIP](https://github.com/Acts19quiz/audacity-ASIO/files/13369080/Languages.zip), extract the contents, and merge the `Language` directory into `C:\Program Files (x86)\Inno Setup 6`. The following files are included:
   * Goes into `C:\Program Files (x86)\Inno Setup 6\Languages\unofficial`:
     * https://github.com/greenshot/greenshot/blob/release/1.3/installer/innosetup/Languages/Bulgarian.isl
     * https://github.com/greenshot/greenshot/blob/release/1.3/installer/innosetup/Languages/Georgian.islu
     * https://github.com/greenshot/greenshot/blob/release/1.3/installer/innosetup/Languages/Slovak.isl
   * Goes into `C:\Program Files (x86)\Inno Setup 6\Languages`:
     * https://github.com/wangwenx190/installer/blob/master/{lang}/Armenian.islu
     * https://github.com/greenshot/greenshot/blob/release/1.3/installer/innosetup/Languages/Greek.isl
     * https://github.com/greenshot/greenshot/blob/release/1.3/installer/innosetup/Languages/SerbianCyrillic.isl
     * https://github.com/greenshot/greenshot/blob/release/1.3/installer/innosetup/Languages/SerbianLatin.isl
3. Copy the `Release` folder from `C:\Code\audacity-ASIO\out\build\x86-Release\bin` to `C:\Code\audacity-ASIO\win`.
4. Download the [Audacity 3.0.2 manual](https://github.com/Acts19quiz/audacity-ASIO/files/13369083/Audacity-3.0.2-manual.zip). After extracting its contents, copy the `manual` directory to `C:\Code\audacity-ASIO\help`.
5. Launch Inno Setup.
6. Select "Open an existing script file". Look for and open `C:\Code\audacity-ASIO\win\Inno_Setup_Wizard\audacity.iss`.
7. Select "Build>Compile". The final line should be:<br/>`*** Finished.`

## Using Audacity-ASIO

Congratulations, you have now built Audacity with ASIO support (and labeling)! Welcome to your (possibly first) foray into the world of programming and building software. It isn't as easy as it's made out to be. There are several undocumented idiosyncrasies that aren't in any steps or guides that will absolutely cause build failures, and you have to solve them on your own with experimentation—but that's why this guide exists.

Navigate to `C:\Code\audacity-ASIO\out\build\x86-Release\bin\Release` to see the fruits of your labour. For a simple solution, you can just copy "Audacity.exe" into your current Audacity program directory, or you can also run it out of where it was built. To take advantage of ASIO features, you'll need one of two things:

* [ASIO4ALL](https://asio4all.org/). You can install this without an ASIO-compatible audio interface or mixer just to verify that the ASIO functionality actually made it in your build. You can change your audio driver to "ASIO" from "MME", "Windows DirectSound", or "Windows WASAPI".<br/>![Audacity_11](https://github.com/Acts19quiz/audacity-ASIO/assets/63941237/7193d60e-6318-415e-8da3-f9fdad098318)
* An [ASIO-compatible audio interface/mixer](https://forum.audacityteam.org/t/easy-way-for-audacity-to-use-asio/31446). If you have one, you don't need ASIO4ALL (and probably shouldn't install it).
  * Note that if you go this route but don't have ASIO4ALL installed, ASIO won't be available as an option within Audacity until you actually connect your interface to your PC via USB and turn it on.

If you followed the optional instructions to build the installer with Inno Setup 6, you can find its output in `C:\Code\audacity-ASIO\win\Inno_Setup_Wizard\Output`.