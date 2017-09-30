**Table of Contents**
  - [Working with CLR applications](#working-with-clr-applications)
  - [Enumerating CLR runtimes in the process](#enumerating-clr-runtimes-in-the-process)
  - [Getting All user AppDomains in the runtime](#getting-all-user-appdomains-in-the-runtime)
  - [Getting system and shared AppDomains](#getting-system-and-shared-appdomains)
  - [Getting all modules loaded in the AppDomain](#getting-all-modules-loaded-in-the-appdomain)
  - [Getting the heap and all objects in it](#getting-the-heap-and-all-objects-in-it)
  - [Getting generation sizes from the heap](#getting-generation-sizes-from-the-heap)
  - [Getting all managed threads from the runtime](#getting-all-managed-threads-from-the-runtime)
  - [Getting managed call stack from the thread](#getting-managed-call-stack-from-the-thread)
  - [Getting last thrown exception in the thread](#getting-last-thrown-exception-in-the-thread)
  - [Enumerating stack objects](#enumerating-stack-objects)
  - [Getting arguments and local variables from function on the call stack](#getting-arguments-and-local-variables-from-function-on-the-call-stack)
  - [Getting static fields from the type](#getting-static-fields-from-the-type)
  - [Working with Variables returned from CLR application](#working-with-variables-returned-from-clr-application)

## Working with CLR applications
Most of the things will work automatically the same way you use it for native applications. When DbgEng.dll doesn't know how to get CLR stack trace correctly, you can find ClrThread and get ClrStackTrace. There are also CLR specific classes that help with debugging CLR applications.
Debugging CLR applications is using [ClrMD](https://github.com/Microsoft/clrmd).

### Enumerating CLR runtimes in the process
```cs
 foreach (Runtime runtime in Process.Current.ClrRuntimes)
     Console.WriteLine(runtime.Version);
```

### Getting All user AppDomains in the runtime
```cs
 foreach (AppDomain appDomain in runtime.AppDomains)
     Console.WriteLine("{0}: {1}", appDomain.Id, appDomain.Name);
```

### Getting system and shared AppDomains
```cs
 Console.WriteLine("{0}: {1}", runtime.SystemDomain.Id, runtime.SystemDomain.Name);
 Console.WriteLine("{0}: {1}", runtime.SharedDomain.Id, runtime.SharedDomain.Name);
```

### Getting all modules loaded in the AppDomain
```cs
 foreach (Module module in appDomain.Modules)
     Console.WriteLine("0x{0:X} {1}", module.Address, module.Name);
```

### Getting the heap and all objects in it
```cs
 Heap heap = runtime.Heap;
 foreach (Variable variable in heap.EnumerateObects())
     Console.WriteLine("({0}) {1}", variable.GetCodeType(), variable.GetPointerAddress());
```

### Getting generation sizes from the heap
```cs
 for (int generation = 0; generation <= 3; generation++)
     Console.WriteLine("{0}: {1}", generation, heap.GetSizeByGeneration(generation));
```

### Getting all managed threads from the runtime
```cs
 foreach (ClrThread thread in runtime.Threads)
     Console.WriteLine("{0}", thread.Id);
```

### Getting managed call stack from the thread
```cs
 ClrThread thread = Thread.Current.FindClrThread();
 if (thread != null)
     foreach (StackFrame frame in thread.ClrCallStack.Frames)
         Console.WriteLine(frame.FunctionNameWithoutModule);
```

### Getting last thrown exception in the thread
```cs
 ClrThread thread = Thread.Current.FindClrThread();
 ClrException exception = thread?.LastThrownException;
 Console.WriteLine(exception?.Message);
```

### Enumerating stack objects
```cs
 ClrThread thread = Thread.Current.FindClrThread();
 foreach (Variable variable in thread.EnumerateStackObjects())
     Console.WriteLine("({0}) {1}", variable.GetCodeType(), variable.GetPointerAddress());
```

### Getting arguments and local variables from function on the call stack
It works the same way as for native debugging with an addition that if DbgEng.dll doesn't recognize CLR call stack correctly, you can use ClrThread.ClrStackTrace to get correct one.
```cs
 Thread thread = Thread.Current;
 foreach (StackFrame frame in thread.StackTrace.Frames)
 {
     Console.WriteLine(frame.FunctionName);
     foreach (Variable argument in frame.Arguments)
         Console.WriteLine("argument '{2}': ({0}) {1}", argument.GetCodeType(), argument.GetPointerAddress(), argument.GetName());
     foreach (Variable local in frame.Locals)
         Console.WriteLine("argument '{2}': ({0}) {1}", local.GetCodeType(), local.GetPointerAddress(), local.GetName());
 }
```

### Getting static fields from the type
You can use the same mechanisms used in native debugging to read CLR static variables. If your application has multiple AppDomains, you can get static variable per AppDomain.
```cs
 Module myModule = Modules.All.Single(m => m.Name = "MyModule");
 CodeType codeType = CodeType.Create("MyType", myModule);
 Variable staticField = codeType.GetStaticField("MyStaticField"); // This will use current AppDomain for CLR applications
 Variable staticField2 = codeType.GetClrStaticField("MyStaticField", Process.Current.ClrRuntimes.First().AppDomains[1]);
 Variable staticField3 = myModule.GetVariable("MyType.MyStaticField");
 Variable staticFeild4 = Process.Current.GetGlobal("MyModule!MyType.MyStaticField");
```

### Working with Variables returned from CLR application
You will walk through field, values the same way you do as with native Variables:
```cs
 // Getting variable fields
 Variable variable = Process.Current.GetGlobal("mymodule!MyType.singleton");
 Variable field = variable.GetField("field");
 // CodeType
 CodeType type = myVariable.GetCodeType();
 // Arrays
 Variable a = Process.Current.GetGlobal("mymodule!MyType.intArrayVariable");
 int i = (int)a.GetArrayElement(0);
 // Strings
 Variable s = Process.Current.GetGlobal("mymodule!MyType.stringVariable");
 ClrString str = new ClrString(s);
 Console.WriteLine(str.Text);
 // Exceptions
 Variable e = Process.Current.GetGlobal("mymodule!MyType.exceptionVariable");
 ClrException exception = new ClrException(e);
 Console.WriteLine(exception.Message);
```
