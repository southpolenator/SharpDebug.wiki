**Table of Contents**
- [Installing C# debug scripts and using it in WinDbg](#installing-c-debug-scripts-and-using-it-in-windbg)
  - [Installing C# debug scripts support](#installing-c-debug-scripts-support)
  - [Loading CsDebugScript plugin into WinDbg](#loading-csdebugscript-plugin-into-windbg)
  - [Executing C# script](#executing-c-script)
  - [Entering interactive mode](#entering-interactive-mode)
  - [Entering UI interactive mode](#entering-ui-interactive-mode)
- [Tutorial scripts](#tutorial-scripts)
  - [Enumerating processes being debugged](#enumerating-processes-being-debugged)
  - [Enumeratung all threads in current process being debugged](#enumeratung-all-threads-in-current-process-being-debugged)
  - [Enumerating all modules in current process being debugged](#enumerating-all-modules-in-current-process-being-debugged)
  - [List all functions on a call stack of the current thread](#list-all-functions-on-a-call-stack-of-the-current-thread)
  - [Accessing local variables](#accessing-local-variables)
  - [Accessing global variables](#accessing-global-variables)
  - [Accessing variable fields](#accessing-variable-fields)
  - [Getting variable type](#getting-variable-type)
  - [Casting variable to built-in type](#casting-variable-to-built-in-type)
  - [Casting variable to user type](#casting-variable-to-user-type)
  - [Casting variable to code type given by string](#casting-variable-to-code-type-given-by-string)
  - [Getting array element of variable array](#getting-array-element-of-variable-array)
  - [Debugging CLR applications](#debugging-clr-applications)
- [Advanced scripting](#advanced-scripting)
  - [How to use using in scripts](#how-to-use-using-in-scripts)
  - [Importing files into scripts](#importing-files-into-scripts)
  - [Referencing assemblies in scripts](#referencing-assemblies-in-scripts)
  - [I would like to automate dump processing with C#](#i-would-like-to-automate-dump-processing-with-c)
- [Exporting User types from PDB file](#exporting-user-types-from-pdb-file)
  - [Sample usage](#sample-usage)
  - [Using XML export configuration file](#using-xml-export-configuration-file)
  - [How transformations work](#how-transformations-work)


## Installing C# debug scripts and using it in WinDbg

### Installing C# debug scripts support
Copy flavor you need from [Offical build location](https://github.com/southpolenator/WinDbgCs/releases) (or build it yourself from [source code](https://github.com/southpolenator/WinDbgCs)) to your local hard drive. Since older builds are linked with Visual Studio 2015, you might need to install [Visual C++ Redistributable for Visual Studio 2015](http://www.microsoft.com/en-us/download/details.aspx?id=48145).

(note for older builds: you can use only release build if you don't have Visual Studio 2015 installed).

### Loading CsDebugScript plugin into WinDbg
Use WinDbg [.load](https://msdn.microsoft.com/en-us/library/windows/hardware/ff563964%28v=vs.85%29.aspx) command and point it to address of CsDebugScript.WinDbg.dll. For example:
```
 .load C:\debuggers\winext\CsDebugScript.WinDbg.dll
```

### Executing C# script
Use <b>!execute</b> command exported from CsDebugScript.WinDbg extension:
```
 !execute path_to_csx_script [optional arguments given to the script]
```
For example:
```
 !execute C:\Scripts\myscript.csx
```
In case you have one more extension that exports <b>!execute</b> command, you must specify extension at the beginning:
```
 !CsDebugScript.execute c:\Scripts\myscript.csx
```

### Entering interactive mode
Use <b>!interactive</b> command exported from CsDebugScript extension:
```
 !CsDebugScript.interactive
```
Interactive mode can execute both WinDbg commands and C# expressions. C# expression saves the state and must end with semicolon (;). WinDbg commands start with #dbg. For example you can enter following commands and not get an error:
```
 var a = Threads[0];
 #dbg kn
 writeln("{0}:{1}", a.Id, a.SystemId);
```
[Screenshots](https://github.com/southpolenator/WinDbgCs/wiki/WinDbg-interactive-mode-screenshots#using-interactive-mode)

### Entering UI interactive mode
Use <b>!openui</b> command exported from CsDebugScript extension:
```
 !CsDebugScript.openui
```
UI interactive mode is more powerful than regular interactive mode as it provides C# editor, completion window, XML documentation, etc.
[Screenshots](https://github.com/southpolenator/WinDbgCs/wiki/WinDbg-interactive-mode-screenshots#using-ui-interactive-mode)

## Tutorial scripts

### Enumerating processes being debugged
```cs
 foreach (Process process in Process.All)
     writeln("{0}:{1} {2}", process.Id, process.SystemId, process.ExecutableName);
 Console.WriteLine("Current process: {0}", Process.Current.SystemId);
```

### Enumeratung all threads in current process being debugged
```cs
 foreach (Thread thread in Thread.All)
     writeln("{0}:{1}", thread.Id, thread.SystemId);
 writeln("Current thread: {0}:{1}", Thread.Current.Id, Thread.Current.SystemId);
```

### Enumerating all modules in current process being debugged
```cs
 foreach (Module module in Module.All)
     writeln("0x{0:X} {1}", module.Offset, module.Name);
```
You can also access modules for a given process:
```cs
 foreach (Module module in Process.Current.Modules)
     writeln("{0}", module.ImageName);
```

### List all functions on a call stack of the current thread
```cs
 foreach (StackFrame frame in Thread.Current.StackTrace.Frames)
     writeln(frame.FunctionName);
```

### Accessing local variables
```cs
 VariableCollection locals = Thread.Current.StackTrace.Frames[0].Locals;
 foreach (Variable l in locals)
     writeln(l.GetName());
 dynamic myVar = locals["myVar"];
 writeln(myVar);
```

### Accessing global variables
```cs
 dynamic globalVariable = Process.Current.GetGlobal("mymodule!globalVariable");
 dynamic staticClassVariable = Process.Current.GetGlobal("mymodule!Class::staticVariable");
```
You can also access through Modules:
```cs
 dynamic globalVariable = Modules.mymodule.globalVariable;
 dynamic staticClassVariable = Modules.mymodule.GetVariable("Class::staticVariable");
```

### Accessing variable fields
```cs
 Variable variable = Process.Current.GetGlobal("mymodule!globalVariable");
 Variable field = variable.GetField("field");
```
Or if you use dynamic:
```cs
 dynamic globalVariable = Modules.mymodule.globalVariable;
 dynamic field = variable.field;
```

### Getting variable type
```cs
 CodeType type = myVariable.GetCodeType();
```

### Casting variable to built-in type
```cs
 Variable variable = Process.Current.GetGlobal("mymodule!globalVariable");
 int intValue = (int)variable;
 ulong ulongValue = (ulong)variable;
```

### Casting variable to user type
```cs
 Variable variable = Process.Current.GetGlobal("mymodule!globalVariable");
 std.wstring s = variable.CastAs<std.wstring>();
```

### Casting variable to code type given by string
```cs
 Variable p = Process.Current.GetGlobal("mymodule!voidPointerVariable");
 writeln(p); // This will print address of void* pointer
 Variable s = p.CastAs("wchar_t*");
 writeln(s); // This will print string value pointed by s
```

### Getting array element of variable array
```cs
 Variable a = Process.Current.GetGlobal("mymodule!intArrayVariable");
 int i = (int)a.GetArrayElement(0);
```
Or by using dynamic:
```cs
 dynamic a = Modules.mymodule.intArrayVariable;
 int i = (int)a[0];
```

### Debugging CLR applications
Please take a look at [Debugging CLR applications with WinDbg or DbgEng.dll](https://github.com/southpolenator/WinDbgCs/wiki/Debugging-CLR-applications-with-WinDbg-or-DbgEng.dll).

## Advanced scripting
Previous examples show that scripts don't have namespace and class definition inside. That part is automatically generated by the script compiler.

### How to use using in scripts
Using C# statement must be located at the top of the script. It is supposed to be used as in any other C# file but its scope is for entire script file:
```cs
 using System;
 using System.Linq;
```

### Importing files into scripts
Having multiple script files is preferable as script files should share common code. For example, having this helper script file, helper.csx:
```cs
 using System;
 
 void HelpMe(string text)
 {
     writeln(text);
 }
```

we can have sample script that is referencing that helper file, script.csx:
```cs
 #load "helper.csx"
 
 Console.Error.WriteLine("This is sample error");
 HelpMe("It works!");
```

### Referencing assemblies in scripts
You now have huge collection of common code and compiling scripts is not that fast any more, you should create .NET library (dll) and just reference it from the script:
```cs
 #r "CsDebugScript.CommonUserTypes.dll"
 using std = CsDebugScript.CommonUserTypes.NativeTypes.std;
 
 var variable = Process.Current.GetGlobal("mymodule!globalVariable");
 var s = variable.CastAs<std.wstring>();
```

### I would like to automate dump processing with C#
Please take a look at [Automate dump processing with C#](https://github.com/southpolenator/WinDbgCs/wiki/Automate-dump-processing-with-C%23).

## Exporting User types from PDB file
You have a lot of classes in your project and you would like to have typed access in scripts or be safe when field gets renamed. Use tool CsDebugScript.CodeGen.App.

### Sample usage
This command will export only MyType from the PDB. Built-in types will also be exported.
```
 CsDebugScript.CodeGen -p myPdb.pdb -t MyType
```
This command will export two user types and if one of them has field that points to another, it will be correctly exported.
```
 CsDebugScript.CodeGen -p myPdb.pdb -t MyType,MySecondType
```

### Using XML export configuration file
```
 CsDebugScript.CodeGen -p -x export.xml
```
Where export.xml looks like:
```xml
 <XmlConfig>
   <Types>
     <Type Name="MyTestClass" />
   </Types>
   <Modules>
     <Module Namespace="MyModule" PdbPath="myPdb.pdb"/>
   </Modules>
   <Transformations>
     <Transformation OriginalType="std::basic_string&lt;wchar_t,${char_traits},${allocator}&gt;" NewType="CsDebugScript.CommonUserTypes.NativeTypes.std.wstring" Constructor="${new}" />
     <Transformation OriginalType="std::vector&lt;${T},${allocator}&gt;" NewType="CsDebugScript.CommonUserTypes.NativeTypes.std.vector&lt;${T}&gt;" Constructor="${new}" />
   </Transformations>
 </XmlConfig>
```

And if you have class MyTestClass in cpp code:
```cpp
 struct MyTestClass
 {
     std::vector<std::wstring> strings;
 };
```
You will get exported code that looks like this (note: for readability not all generated code is shown):
```cs
 public partial class MyTestClass
 {
     UserMember<std.vector<std.wstring>> _strings;
 
     public MyTestClass(Variable variable)
     {
         _strings = UserMember.Create(() => new std.vector<std.wstring>(variable.GetField("strings"));
     }
 
     public std.vector<std.wstring> strings { get { return _strings.Value; } }
 }
```

### How transformations work
Transformation has three properties that defines it:
* OriginalType - consists of original type and template arguments that are being extracted
* NewType - transformation string that generates the new type
* Constructor - transformation string that generates constructor (body of the lambda that is used with UserMember.Create function)

Template arguments are extracted from OriginalType string and can be used inside transformation strings. Here is the list of predefined variables:

| Variable | Value |
|----------|-------|
| ${field} | Maps to: variable.GetField("[field_name]") |
| ${fieldOffset} | Maps to: variable.GetFieldOffset("[field_name]") |
| ${newType} | It maps to output of NewType trasformation string |
| ${className} | Replaced with UserType that is currently being exported |
| ${new} | new ${newType}(${field}) |
| ${newOffset} | new ${newType}(${field}, ${fieldOffset}) |
| ${cast} | (${newType})${field} |
