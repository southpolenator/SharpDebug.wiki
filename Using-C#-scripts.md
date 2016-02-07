## Installing C# scripts and using it in WinDbg

### Installing C# scripts support
Copy flavor you need from [releases](https://github.com/southpolenator/WinDbgCs/releases) page (or build it yourself from [source code](https://github.com/southpolenator/WinDbgCs/)) to your local hard drive.
Since builds are linked with Visual Studio 2015, you need to install [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145).
> note: you can use only release build if you don't have Visual Studio 2015 installed

### Loading CsScripts plugin into WinDbg
Use WinDbg [.load](https://msdn.microsoft.com/en-us/library/windows/hardware/ff563964%28v=vs.85%29.aspx) command and point it to address of CsScripts.dll. For example:

`.load C:\debuggers\winext\CsScripts.dll`
