## What is a probe
A probe is an executable code deployed directly to the analysed instance. It runs within the instance's context and has access to the same data as the instance itself (e.g. cache items). The KInspector contains API to automatically install and uninstall the probe files from the analysed instance.

## Why do we need a probe?
Most modules query the database in order to analyse the Kentico instance. Some access the file system to do so. But in some cases, you might need to utilize the API of the analysed instance. This could be achieved by referencing the proper version of Kentico DLLs in the KInspector tool and adding the analysed instance connection string to the config file, but it would require bundling lots of DLLs with the tool. That's why such approach is discouraged.

## Code of a probe
The code of a probe should work in both Web Site and Web Application environment. One of the possible approaches utilizes Web Forms _(.aspx file)_ with CodeFile and designer file _(.designer.cs)_. Such Web Forms can be compiled at runtime by either Web Site or Web Application _(important: even in Web Application, the Web Form uses CodeFile instead of CodeBehind attribute in its Page element in .aspx file)_. All you have to do is place your probe's files to _.\ProbeData_ folder within the KInspector tool and call the _ProbeHelper.EnsureProbeInstallation_ method at the beginning of your module. This results in copying the ProbeData folder's content to the analysed instance's folder _(e.g. C:\inetpub\wwwroot\<myInstance>\CMS for Kentico 8)_.

The probe should work with as much Kentico instance versions as possible. For that reason, you should rather avoid shipping precompiled DLLs in the ProbeData, since they would most likely reference Kentico libraries with a specific version and would require binding redirects being configured in the target instance's web.config. Moreover, if the DLL would be meant to be automatically discovered by the analysed Kentico instance, it would have to be signed (i.e. have a strong name).

## Retrieving probe results
Since the probe is expected to provide some kind of analytical data for the tool, you will most likely need to retrieve the result of its execution. It's recommended to do an HTTP request to load the data from the target instance and then work with those data (although it could just display information to the user in the Web Form's markup, requiring the user to access the URL of the probe's Web Form within the analysed instance).

## Uninstallation of a probe
Uninstallation should be ensured in the code each time the module finishes its work.

## Example
Thake a look at the implementation of the [CacheItemsModule.cs](https://github.com/Kentico/KInspector/blob/master/KInspector.Modules/Modules/General/CacheItemsModule.cs) and the related [probe file](https://github.com/Kentico/KInspector/tree/master/KInspector.Modules/ProbeData/CMSPages).

## Questions you might want to ask

### KInspector is not a Web Form application, why is probe an .aspx file?
The probe's code is not executed by KInspector itself. It is deployed to the analysed instance (i.e. Kentico Web Site or Web Application) where it runs within IIS. You still have to implement a KInspector module, which will utilize the data obtained by your probe.

### Why is probe an .aspx file and not a handler?
It can be anything, even a handler. But handler's code is usually compiled in a DLL (if not written directly in the .ashx file, which is not very nice). And if the handler requires access to the Kentico API, the handler's DLL has to reference Kentico's DLLs. But when you compile your handler's DLL with Kentico 8 libraries, you have to make sure it will work with Kentico 7, 8.1, 8.2, XY as well. That usually requires setting binding redirects in the config file of the web, which is another complication for you.

### KInspector compilation fails after adding a new .aspx probe file
Most likely, you have forgotten to set the Build Action to Content in the _.aspx_ (or _.aspx.cs_ or _.designer.cs_) file's Properties in Visual Studio. You do not want the KInspector tool to compile the .aspx Web Form's code, you want the analysed Kentico instance to do so.

### My new .aspx probe file works fine with Web Site but shows errors in Web Application
Make sure in the .aspx file, the Page element uses CodeFile and not CodeBehind attribute to specify the Web Form's code (IIS can compile code files at runtime whereas it expects code behind to be already compiled).
Make sure the Web Form consists of _.aspx_, _.aspx.cs_ and _.designer.cs_ files. If you have developed your probe in Kentico Web Site environment, the designer file will be missing. You should develop in a Web Application environment and then just make sure the CodeBehind attribute is replaced by CodeFile.