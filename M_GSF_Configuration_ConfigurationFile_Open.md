# ConfigurationFile.Open Method 
 

Opens application config file at the specified *configFilePath*.

**Namespace:**&nbsp;<a href="N_GSF_Configuration">GSF.Configuration</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> Open(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configFilePath
)
```

**VB**<br />
``` VB
Public Shared Function Open ( 
	configFilePath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a>^ Open(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configFilePath
)
```

**F#**<br />
``` F#
static member Open : 
        configFilePath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Configuration.ConfigurationFile.Open = function(configFilePath);
```


#### Parameters
&nbsp;<dl><dt>configFilePath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path of the config file that belongs to a Windows or Web application.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a><br />An <a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile</a> object.

## See Also


#### Reference
<a href="T_GSF_Configuration_ConfigurationFile">ConfigurationFile Class</a><br /><a href="N_GSF_Configuration">GSF.Configuration Namespace</a><br />