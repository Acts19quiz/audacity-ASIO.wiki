## Detailed build instructions (Windows only)

(tl;dr: If you want to skip the history lesson and just get right to it, go to [#prerequisites](#prerequisites).)

Yes, I am aware that Audacity has an official Wiki (well, _had_, as the Wiki was removed entirely and https://wiki.audacityteam.org/ now redirects to https://support.audacityteam.org/troubleshooting/missing-features#audacity-wiki – oops!) both with normal build instructions, as well as instructions on how to make a build with ASIO support. As a matter of fact, there are several such Wikis and/or build pages—and that's why this is here, to boil everything down and list step-by-step everything I had to do exactly to the letter. I hope this will be useful, as no such guide to this date is constructed this way. This is all of the information I gleamed from untangling the several different guides Audacity has put out, as well as information I had to learn on my own.

Official instructions for building Audacity (3.0.2) could formerly be found at the following differing locations:

* https://github.com/audacity/audacity/blob/Audacity-3.0.2/win/build.txt
* [https://www.audacityteam.org/download/source/](https://web.archive.org/web/20210725052027/https://www.audacityteam.org/download/source/)
  * While it seems normal as of this date, at least back then, Audacity required a customized version of the wxWidgets library to work, but [earlier versions of this page](https://web.archive.org/web/20181226023333/https://www.audacityteam.org/download/source/) left that detail out, leading to build failures for unknown causes.
* [https://wiki.audacityteam.org/wiki/Developing_On_Windows](http://web.archive.org/web/20210507011822/https://wiki.audacityteam.org/wiki/Developing_On_Windows)
  * For a period of time, Audacity actually had two different build instruction pages for Windows on the same Wiki. By 3.0.2's release, the original one was mercifully blanked. However, before then, [both pages were kept up](http://web.archive.org/web/20221112204414/https://wiki.audacityteam.org/w/index.php?title=Developing_On_Windows&oldid=36649), with this one being the older one. Included was outdated information, such as Visual Studio 2013 being required (when at that time, [2017 or later](https://github.com/audacity/audacity/blob/Audacity-2.3.0/win/build.txt) was mandatory), as well as (again) the lack of instructions regarding using Audacity's customized version of wxWidgets.
* [https://wiki.audacityteam.org/wiki/Building_On_Windows](http://web.archive.org/web/20210507011232/https://wiki.audacityteam.org/wiki/Building_On_Windows)
  * The second Windows instruction page on the official Wiki. While this page had more up-to-date information, it does question why a second page was created in the first place (with two differing set of instructions) when merely updating the first page would have prevented having conflicting instructions.
* https://github.com/audacity/audacity/blob/ba90a562c2d7fe10e8b6596803e5811189bdd1c8/BUILDING.md
  * For reasons beyond my understanding, the BUILDING.md instructions for using the CMake GUI never worked (despite CMake working on other similar open source projects), which is why I based my own instructions on the build.txt information.

Period release information for Audacity 3.0.2 can (or could) be found here:

* [https://www.audacityteam.org/download/windows/](https://web.archive.org/web/20210725054630/https://www.audacityteam.org/download/windows/)
* [https://www.audacityteam.org/audacity-3-0-2-released/](https://web.archive.org/web/20230720152554/https://www.audacityteam.org/audacity-3-0-2-released/)
* [https://wiki.audacityteam.org/wiki/Release_Notes_3.0.2](https://web.archive.org/web/20221123144758/https://wiki.audacityteam.org/wiki/Release_Notes_3.0.2)
* https://github.com/audacity/audacity/releases/tag/Audacity-3.0.2

### Prerequisites

* Have a Windows operating system ([ASIO support is Windows-only](https://www.bluskysoftware.com/audacity/asio-and-audacity/)).