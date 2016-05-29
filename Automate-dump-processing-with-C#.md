## Creating a new project using Visual Studio
* Create a new project (you can use Console Application)
* Add NuGet package [CsDebugScript.UI](https://www.nuget.org/packages/CsDebugScript.UI)
* Add code that looks like this:  
`var debugClient = DbgEngManaged.DebugClient.OpenDumpFile("path_to_dump_file", "symbol_path;srv*");`  
`CsDebugScript.Engine.Context.Initialize(debugClient);`  
`CsDebugScript.Executor.ShowInteractiveWindow(true);`
* Instead of opening interactive window, you can add: `using CsDebugScript;` and execute any code that can be executed in the script.

## Sample project
Please take a look at [CsDebugScript.Engine.Test](https://github.com/southpolenator/WinDbgCs/blob/master/Tests/CsDebugScript.Engine.Test/Program.cs). It shows how to:
* Open a dump
* Execute some C# code against it
* Execute C# script