To make debugging from Visual Studio possible, a few things must be configured correctly.

# Project Settings

## Build Events
Add a *Post-build event* to create a ``Plugins`` sub-folder where XrmToolBox looks for plugin assemblies.

![Project Post-build event](https://raw.githubusercontent.com/wiki/MscrmTools/XrmToolBox/Images/Debug/ProjectPostBuildEvent.png)

Sample post-build event:
```
if $(ConfigurationName) == Debug (
  IF NOT EXIST Plugins mkdir Plugins
  move /Y MyLittleCompany.*.dll Plugins
  move /Y MyLittleCompany.*.pdb Plugins
)
```

## Debug

Define external program to start for debugging.

![Project Debug program](https://raw.githubusercontent.com/wiki/MscrmTools/XrmToolBox/Images/Debug/ProjectDebug.png)

Sample path:
```
C:\Dev\Labb\MyXTBPlugin\MyXTBPlugin\bin\Debug\XrmToolBox.exe
```
Command line arguments used to specify the current working folder for XrmToolBox:
```
/overridepath:.
```

# Project configuration file

As expected versions of some dependencies might be different between your own plugin and XrmToolBox itself, and to automatically enable connection logging, the sample ``XrmToolBox.exe.config`` file from hte XrmToolBox NuGet package should be added to the project.

## Add configuration file

Right-click the project, select *Add - Existing item...*

![Add XrmToolBox.exe.config](https://raw.githubusercontent.com/wiki/MscrmTools/XrmToolBox/Images/Debug/AddConfigFile.png)

Browse to the ``packages`` folder under your solution, and latest version folder for the XrmToolBox package.

To make sure the configuration file is available run-time, go to properties for the file and set *Copy to Output Directory = Copy always*.

![XrmToolBox.exe.config properties](https://raw.githubusercontent.com/wiki/MscrmTools/XrmToolBox/Images/Debug/ConfigFileProperties.png)


## Update configuration file

Some dependencies might not be specified in the sample configuration file.
Copy missing ``dependentAssembly`` blocks from the ``app.config`` file in the project and paste these blocks into the added configuration file.

![Add dependentAssemblies](https://raw.githubusercontent.com/wiki/MscrmTools/XrmToolBox/Images/Debug/DependentAssemblies.png)

In this case, ``Microsoft.Xrm.Tooling.Connector`` and ``NuGet.Core`` were needed.

# Command line arguments

## Plugin

When developing and debugging your plugin, adding the ``/plugin:`` command line parameter helps a few clicks, as it opens the plugin immediately on startup of XrmToolBox.
If your plugin name (as specified in the plugin description class) contains spaces, the whole argument should be contained in double quotation.
Sample plugin argument:
```
/plugin:Iconator
"/plugin:My XTB Plugin"
```

## Connection

In the same way as automatically starting a plugin it is possible to connect to an organization by using the ``/connection:`` argument.
Sample connection argument:
```
/conenction:MyDemoOrg
"/connection:My New DemoOrg"
```
