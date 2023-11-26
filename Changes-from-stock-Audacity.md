## Files changed from stock Audacity 3.0.2

All of the following changes pertain solely to adding "ASIO" to program naming and labeling.

\images\ASIO-compatible-logo-Steinberg-TM-BW_r136Strongy200.png
> New file.

\images\AudacityLogoWithName.xpm
> Add ASIO logo in accordance with Steinberg's logo policy.

\src\menus\HelpMenus.cpp<br/>
`         Command( wxT("About"), XXO("&About Audacity ASIO..."), FN(OnAbout),// Acts 19 quiz`<br/>
\src\AboutDialog.cpp<br/>
  * Add under `      << ProgramName`:
  * `      << XO(" ASIO")// Acts 19 quiz`
  * Under:
  * ```
      << XO("The name %s is a registered trademark of Dominic Mazzoni.")
         .Format( Verbatim("<b>%s</b>").Format( ProgramName ) )
      << wxT("<br><br>")
    ```
  * Add:
  * ```
      << wxT("&nbsp; &nbsp; ")// Acts 19 quiz
      << XO("<b>ASIO</b> (Audio Stream I/O) is a registered trademark of Steinberg Media Technologies GmbH.")// Acts 19 quiz
      << wxT("<br><br>")// Acts 19 quiz
    ```

\src\AllThemeResources.h<br/>
  1. `#define LOGOWITHNAME_WIDTH 506`
  2. `#define LOGOWITHNAME_WIDTH 721// Acts 19 quiz`

\src\HelpText.cpp<br/>
`         << wxT("<center><h3>Audacity ASIO ")// Acts 19 quiz`<br/>
\src\ProjectFileIO.cpp<br/>
`      name = _TS("Audacity ASIO");// Acts 19 quiz`<br/>
\src\ProjectManager.cpp<br/>
`   auto msg = XO("Welcome to Audacity ASIO version %s")// Acts 19 quiz`<br/>
\src\SplashDialog.cpp<br/>
`   :  wxDialogWrapper(parent, -1, XO("Welcome to Audacity ASIO!"),// Acts 19 quiz`<br/>
\win\Inno_Setup_Wizard\audacity.iss<br/>
`OutputBaseFilename=audacity-ASIO-win-{#AppVersion}`<br/>
`AppVerName=Audacity ASIO {#AppVersion}`<br/>
`DefaultDirName={pf}\Audacity-ASIO`<br/>
\win\audacity.rc<br/>
`            VALUE "ProductName", "Audacity ASIO"// Acts 19 quiz`