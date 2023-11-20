# Tenacity: Detailed build instructions (Windows only)

**(tl;dr: If you want to skip the history lesson and just get right to it, go to [#prerequisites](#prerequisites).)**

The build instructions for Tenacity with ASIO are similar to Audacity, but differs in some very important aspects, many of which remain undocumented outside of this Wiki.

The entire timeline of ASIO compatibility with Tenacity is rather muddy.

1. [August 2021](https://github.com/tenacityteam/tenacity-legacy/pull/492#issuecomment-903337215): Tenacity got ASIO integration.
2. [January 2023](https://lists.sr.ht/~tenacity/tenacity-discuss/%3C003901d930e8%24cebed8a0%246c3c89e0%24%40comcast.net%3E): Tenacity did not support ASIO integration (it lost it?).
3. [February 2023](https://codeberg.org/tenacityteam/tenacity/issues/145): Tenacity got ASIO integration (it got it back again?).

Making things even muddier is the fact that Tenacity substantially changed how ASIO is meant to be handled. While Audacity's ASIO build steps are more or less the same from 2021 to now, Tenacity moved it over to the [PortAudio](https://www.portaudio.com/) third-party library. This made the Audacity build steps useless, and required an entirely new way to build PortAudio—which is yet the more difficult because PortAudio is built automatically as part of the Tenacity build process with [Microsoft's vcpkg utility](https://github.com/microsoft/vcpkg). This further complicates both the process of modifying and building PortAudio manually, as well as any guides out there that happen to address building ASIO into PortAudio.

Exampling the absence of documentation: PortAudio's [official guide](https://www.portaudio.com/docs/v19-doxydocs/compile_windows_asio_msvc.html) is from 2010, out of date (the CMake flags have changed since then), and bears little relevancy to both Visual Studio today and how Tenacity handles PortAudio and ASIO. Microsoft's [official vcpkg documentation](https://github.com/microsoft/vcpkg/blob/2023.10.19/ports/portaudio/portfile.cmake) refers to auto-building ASIO support into PortAudio by merely the ASIO SDK into a "sister folder" of PortAudio, but it refers to a non-existent folder and doesn't say what to name the ASIO SDK folder (since whatever compiler you use isn't going to be able to find a folder with an arbitrary name like `asiosdk_2.3.3_2019-06-14`.

With conflicting information and [a lack of documentation and demonstrated steps on how to actually do it](https://codeberg.org/tenacityteam/tenacity/issues/145#issuecomment-835400) (as demonstrated [here](https://tenacityaudio.org/docs/_content/ASIO.html)), it's incumbent upon me to provide these build steps (that I had to discover myself through trial-and-error) so that they exist somewhere on the internet.