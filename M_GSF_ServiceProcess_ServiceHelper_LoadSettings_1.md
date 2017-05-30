# ServiceHelper.LoadSettings Method (Boolean)
 

Loads saved settings of the <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a> from the config file if the <a href="P_GSF_ServiceProcess_ServiceHelper_PersistSettings">PersistSettings</a> property is set to true.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void LoadSettings(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeServiceComponents
)
```

**VB**<br />
``` VB
Public Sub LoadSettings ( 
	includeServiceComponents As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void LoadSettings(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeServiceComponents
)
```

**F#**<br />
``` F#
member LoadSettings : 
        includeServiceComponents : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function LoadSettings(includeServiceComponents);
```


#### Parameters
&nbsp;<dl><dt>includeServiceComponents</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />A boolean value that indicates whether the settings of <a href="P_GSF_ServiceProcess_ServiceHelper_ServiceComponents">ServiceComponents</a> are to be loaded.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="Overload_GSF_ServiceProcess_ServiceHelper_LoadSettings">LoadSettings Overload</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />