Creating a new KInspector module requires two basic things:

1. Creating a class implementing the KInspector.Core.IModule interface.
2. Placing this class within the KInspector.Modules project

All implementations of _IModule_ interface are automatically discovered at runtime and displayed in the UI.

## IModule interface implementation
The interface contains two methods:
 * **GetModuleMetadata** - returns `ModuleMetadata` object that consists of module name, its description and list of supported Kentico versions
 * **GetResults** - returns `ModuleResults` object with actual results (can be e.g. a `DataTable`) and a status code.
As an example, take a look at the implementation of the [Application restarts](https://github.com/Kentico/KInspector/blob/master/KInspector.Modules/Modules/EventLog/ApplicationRestartsModule.cs) module.

You should always provide users with sufficient and relevant information on what the module does and how to interpret the results (either by including your own description or via external links). Put these information to `ModuleMetadata.Comment` property.

## Module files
When developing new modules within the KInspector.Modules project, follow the following file structure:
- SQL Script
    - _.\Scripts_ folder or subfolder 
    - In the file's properties, don't forget to set **Copy to Output Directory** to _Copy Always_
- C# module code
    - _.\Modules_ folder or subfolder
- Probe file
    - _.\ProbeData_ folder or subfolder
    - In the file's properties, don't forget to set **Copy to Output Directory** to _Copy Always_ and set the **Build Action** to _Content_.

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/KInspector/wiki/Writing-a-custom-module?pixel)