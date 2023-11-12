## Detailed build instructions (Windows only)

Yes, I am aware that Audacity has an official Wiki both with normal build instructions, as well as instructions on how to make a build with ASIO support. As a matter of fact, there are several such Wikis and/or build pages—and that's why this is here, to boil everything down and list step-by-step everything I had to do exactly to the letter. I hope this will be useful, as no such guide to this date is constructed this way. This is all of the information I gleamed from the several different guides Audacity has put out, as well as information I had to learn on my own.

Information for building Audacity (3.0.2) could formerly be found at the following locations:

* https://github.com/audacity/audacity/blob/Audacity-3.0.2/win/build.txt
* https://web.archive.org/web/20210725052027/https://www.audacityteam.org/download/source/ (while it seems normal as of this date, at least back then, Audacity required a customized version of the wxWidgets library to work, but [earlier versions of this page](https://web.archive.org/web/20181226023333/https://www.audacityteam.org/download/source/) left that detail out, leading to build failures for unknown causes)
* http://web.archive.org/web/20210507011822/https://wiki.audacityteam.org/wiki/Developing_On_Windows (mercifully blank at the time

### Prerequisites

* Have a Windows operating system ([ASIO support is Windows-only](https://www.bluskysoftware.com/audacity/asio-and-audacity/)).