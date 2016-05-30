## Creating a new project that uses only engine and DbgEng
* Create a new project (you can use Console Application)
* Add NuGet package [CsDebugScript.Engine](https://www.nuget.org/packages/CsDebugScript.Engine)
* Add initialization code:  
`using CsDebugScript;`  
`var debugClient = DbgEngManaged.DebugClient.OpenDumpFile("path_to_dump_file", "symbol_path;srv*");`  
`CsDebugScript.Engine.Context.Initialize(debugClient);`  
`// After this line, you can execute any code that can be executed in the script`

## Creating a new project that uses scripting and UI
* Create a new project (you can use Console Application)
* Set .NET version to 4.6
* Add NuGet package [CsDebugScript.UI](https://www.nuget.org/packages/CsDebugScript.UI)
* Add initialization code:  
`var debugClient = DbgEngManaged.DebugClient.OpenDumpFile("path_to_dump_file", "symbol_path;srv*");`  
`CsDebugScript.Engine.Context.Initialize(debugClient);`  
`CsDebugScript.Executor.ShowInteractiveWindow(true);`
* Before opening interactive window, you can do additional initialization of interactive window by executing `CsDebugScript.Executor.Interpret("<C# code>");`
* Instead of opening interactive window, you can execute scripts:  
`CsDebugScript.Executor.Execute("path_to_script");`

## Sample project
Please take a look at [CsDebugScript.Engine.Test](https://github.com/southpolenator/WinDbgCs/blob/master/Tests/CsDebugScript.Engine.Test/Program.cs). It shows how to:
* Open a dump
* Execute some C# code against it
* Execute C# script