## Files changed from stock Tenacity

These are the changes from stock Tenacity, accurate as of [v1.3.3](https://codeberg.org/tenacityteam/tenacity/releases/tag/v1.3.3). Some changes are necessary to compile, while others are for ASIO-specific labeling and file names. If you want to find a specific line, press `Ctrl + F` on your keyboard and copy the line from the "1." you want to search for.

\src\tracks\labeltrack\ui\LabelGlyphHandle.cpp
  1. `#include "../../../images/Cursors.h"`
  2. `#include "../../../../images/Cursors.h"`

\src\tracks\playabletrack\wavetrack\ui\WaveClipTrimHandle.cpp
  1. `#include "../../../images/Cursors.h"`
  2. `#include "../../../../../images/Cursors.h"`

\vcpkg\overlay\ports\portaudio\portfile.cmake
  * Add under `    OPTIONS`:<br/>`	-DPA_USE_ASIO=ON`

\vcpkg\ports\soundtouch\portfile.cmake
  1. `    SHA512 c9d110b06cafb79968c94c4d206360b9ea9673d63eaf1470b097a39acf18b5b9cd53759f2656ff8963c6eee6a36fecdf1ea9aa7dc014fbf8bbee0dcfb8e4e438`
  2. `    SHA512 016717c9539acf8f59b74dc1e70a4ffe628f923db2d23a7d71d9544a6b23b5aa602d2cf3f18f990647d996b2ab46e53756e4eddee9e2e6539e1704e8fa5f3519`