These are notes for the core team on how we set up our build server.

0. Set up ACLs for Jenkins endpoint on Azure.  (Github's IPs: https://github.com/blog/1457-upcoming-ip-address-changes)
1. Install Jenkins
   1. Loosely followed [my instructions from RC v4](http://refreshcache.github.io/presentations/2012/HTML/RC2012-NickA-DailyBuilds/assets/fallback/index.html)
2. Install Visual Studio 2013 Express (for 4.5.1 and reduced complexity)
3. Install [Sandcastle Help File Builder](http://shfb.codeplex.com/downloads/get/797040)
  1. Skip install of the two Help File Formats
  2. Press "Install SHFB" button.
     1. Use `C:\Program Files (x86)\EWSoftware\Sandcastle Help File Builder\` for install path.
  3. Skip install of 'Sandcastle Help File Builder Visual Studio Package'
  4. Skip install of MAML Schema IntelliSense
  5. Skip install of MAML Snippet Files
  6. Skip install of Visual Studio Spell Checker
  6. Loosely followed [these instructions](http://broadcast.oreilly.com/2010/09/build-html-documentation-for-y.html)
4. Configure Sandcastle's environment variables
   1. `set DXROOT=c:\Program Files (x86)\EWSoftware\Sandcastle Help File Builder`
   2. `set SHFBROOT=%DXROOT%`
   3. `set LANGUAGE=%SHFBROOT%\SandcastleBuilderGUI.exe`
5. Add Build step into Jenkins to "Execute Windows Batch Command"
   1. "Build\buildrockdocs.bat"