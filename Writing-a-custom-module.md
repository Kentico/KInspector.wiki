Creating a new KInspector module requires two basic things:

1. Creating a class implementing the KInspector.Core.IModule interface.
2. Placing the resulting DLL in the same folder as the KInspector executable

Thanks to the utilization of Ninject, all implementations of _IModule_ interface are automatically discovered at runtime. Typically you will develop new modules in the current KInspector solution (all module implementations are located in KInspector.Modules project) so step 2 can be omitted.

## IModule interface implementation
The interface contains two methods - **GetModuleMetadata** and **GetResults** which describe the module functionality (by utilizing the ModuleMetadata class) and get the results of module execution respectively. For example, take a look at the [Application restarts](https://github.com/Kentico/KInspector/blob/master/KInspector.Modules/Modules/EventLog/ApplicationRestartsModule.cs) module implementation.

You should always provide users with sufficient and relevant information regarding what the module does and how to interpret the results (either by including your own description or via external links).

## Module files
When developing new modules within the KInspector.Modules project, follow the following file structure:
- SQL Script
    - _.\Scripts_ folder or subfolder 
    - In the file's properties don't forget to set **Copy to Output Directory** to _Copy Always_
- C# module code
    - _.\Modules_ folder or subfolder
- Probe file
    - _.\ProbeData_ folder or subfolder
    - In the file's properties don't forget to set **Copy to Output Directory** to _Copy Always_ and set the **Build Action** to _Content_.