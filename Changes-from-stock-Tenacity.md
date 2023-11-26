## Files changed from stock Tenacity

These are the changes from stock Tenacity, accurate as of [v1.3.3](https://codeberg.org/tenacityteam/tenacity/releases/tag/v1.3.3).

### Necessary to Compile

Some changes are necessary to compile, while others are for ASIO-specific labeling and file names. If you want to find a specific line, press `Ctrl + F` on your keyboard and copy the line from the "1." you want to search for.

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

### Optional ASIO Labeling

\images\TenacityLogoWithName.xpm
> Add ASIO logo in accordance with Steinberg's logo policy.

\src\menus\HelpMenus.cpp<br/>
`              Command( wxT("About"), XXO("&About Tenacity ASIO..."), FN(OnAbout), AlwaysEnabledFlag )// Acts 19 quiz`<br/>
\src\AboutDialog.cpp<br/>
`      << ProgramName + " ASIO"// Acts 19 quiz`<br/>
  * Add under `      << XO("\'Audacity\' is a registered trademark of MuseCY SM Ltd")`:
  * ```
      << wxT("<p><br>")// Acts 19 quiz
      << XO("\'ASIO\' (Audio Stream I/O) is a registered trademark of Steinberg Media Technologies GmbH")// Acts 19 quiz
    ```

\src\AllThemeResources.h<br/>
  1. `#define LOGOWITHNAME_WIDTH 506`
  2. `#define LOGOWITHNAME_WIDTH 721// Acts 19 quiz`

\srx\HelpText.cpp<br/>
`         << XO("Welcome to Tenacity ASIO!")// Acts 19 quiz`<br/>
`         << XO("You are using Tenacity ASIO %s. Tenacity is a fork of Audacity").Format(TENACITY_VERSION_STRING)// Acts 19 quiz`<br/>
\src\ProjectFileIO.cpp<br/>
`      name = _TS("Tenacity ASIO");// Acts 19 quiz`<br/>
\src\ProjectManager.cpp<br/>
`   auto msg = XO("Welcome to Tenacity ASIO version %s")// Acts 19 quiz`<br/>
\src\SplashDialog.cpp<br/>
`   :  wxDialogWrapper(parent, -1, XO("Welcome to Tenacity ASIO!"),// Acts 19 quiz`<br/>
\win\tenacity.rc<br/>
`            VALUE "ProductName", "Tenacity ASIO"// Acts 19 quiz`