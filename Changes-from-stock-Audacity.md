## Files changed from stock Audacity 3.0.2

All of the following changes pertain solely to adding "ASIO" to program naming and labeling.

\src\menus\HelpMenus.cpp<br/>
`         Command( wxT("About"), XXO("&About Audacity ASIO..."), FN(OnAbout),// Acts 19 quiz`<br/>
\src\AboutDialog.cpp<br/>
  * Add under `      << ProgramName`:<br/>
  * `      << XO(" ASIO")// Acts 19 quiz`<br/>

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