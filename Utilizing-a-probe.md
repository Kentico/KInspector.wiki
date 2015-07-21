Most modules query the database in order to analyse the Kentico instance. Some access the file system to do so. But in some cases, you might need to utilize the API of the analysed instance. This could be achieved by referencing the proper version of Kentico DLLs in the KInspector tool and adding the analysed instance's connection string to the config file. Since it would require bundling lots of DLLs with the tool, such approach is discouraged. To satisfy the need for API calls, the KInspector has embedded support for so-called probe.

## What is a probe
A probe is an executable code deployed directly to the analysed instance. It runs within the instance's context and has access to the same data as the instance itself (e.g. cache items). The KInspector tool has API to automatically install and uninstall the probe files from the analysed instance.

## Code of a probe
The code of a probe should work in both web site and web application environment. One of possible approaches utilizes web forms (.aspx file) with CodeFile and designer file (.designer.cs). Such web forms can be compiled at runtime by either web site or web application (important: even in web application, the web form uses CodeFile instead of CodeBehind attribute in its Page element in .aspx file). All you have to do is place your probe's files to .\ProbeData folder within the KInspector tool and call the ProbeHelper.EnsureProbeInstallation method at the beginning of your module. This results in copying the ProbeData folder's content to the analysed instance's folder (e.g. C:\inetpub\wwwroot\<myInstance>\CMS for Kentico 8). Please note that currently the files are simply copied, therefore creation of a folder structure under ProbeData, which does not exist in the target instance, will most likely cause an error at the time of installation (since parent folder will not exist).

The probe should work with as much Kentico instance versions as possible. For that reason, you should rather avoid shipping precompiled DLLs in the ProbeData, since they would most likely reference Kentico libraries with specific version and would require binding redirects being configured in the target instance's web.config. Moreover, if the DLL would be meant to be automatically discovered by the analysed Kentico instance, it would have to be signed (i.e. have a strong name).

## Retrieving probe results
Since the probe is expected to provide some kind of analytical data for the tool, you will most likely need to retrieve the result of its execution (although it could just display information to the user in the web form's markup, requiring the user to access the URL of the probe's web form within the analysed instance).

The KInspector tool has a built-in support for retrieval of the data from a probe, if it produces matrix data, rendered in a table. You can leverage the DataHelper.ParseSimpleTableFromHtml method. Basically, all you have to do is render a table element with certain id attribute value in the web form's markup and than retrieve the rendered markup in your module. For an example of such approach, see CacheItemsModule.cs in KInspector tool's source (please note that it is rather a proof of concept and the mechanism of data retrieval might evolve over time).

## Uninstallation of a probe
Uninstallation should be done automatically each time the module finishes its work.

## Example

TODO

## Questions you might want to ask

### KInspector is not a web form application, why is probe an .aspx file?

The probe's code is not executed by KInspector itself. It is deployed to the analysed instance (i.e. Kentico web site or web application) where it runs within IIS. You still have to implement a KInspector module, which will utilize the data obtained by your probe.

### Why is probe an .aspx file and not a handler?

It can be anything, even a handler. But handler's code is usually compiled in a DLL (if not written directly in the .ashx file, which is not very nice). And if the handler requires access to the Kentico API, the handler's DLL has to reference Kentico's DLLs. But when you compile your handler's DLL with Kentico 8 libraries, you have to make sure it will work with Kentico 7, 8.1, 8.2, XY as well. That usually requires setting binding redirects in the config file of the web, which is another complication for you.

### KInspector compilation fails after adding a new .aspx probe file

Most likely, you have forgotten to set the Build Action to Content in the .aspx (or .aspx.cs or .designer.cs) file's Properties in Visual Studio. You do not want the KInspector tool to compile the .aspx web form's code, you want the analysed Kentico instance to do so.

### My new .aspx probe file works fine with web site but shows errors in web application
Make sure in the .aspx file, the Page element uses CodeFile and not CodeBehind attribute to specify the web form's code (IIS can compile code files at runtime whereas it expects code behind to be already compiled).
Make sure the web form consists of .aspx, .aspx.cs and .designer.cs files. If you have developed your probe in Kentico web site environment, the designer file will be missing. You should develop in web application environment and then just make sure the CodeBehind attribute is replaced by CodeFile.