# ConfigurationFrame.GetCachedConfiguration Method 
 

Deserializes cached configuration, if available.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> GetCachedConfiguration(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> fromCache
)
```

**VB**<br />
``` VB
Public Shared Function GetCachedConfiguration ( 
	configurationName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	fromCache As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
) As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ GetCachedConfiguration(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> fromCache
)
```

**F#**<br />
``` F#
static member GetCachedConfiguration : 
        configurationName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        fromCache : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Anonymous.ConfigurationFrame.GetCachedConfiguration = function(configurationName, fromCache);
```


#### Parameters
&nbsp;<dl><dt>configurationName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of the configuration to get file name for.</dd><dt>fromCache</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Set to True retrieve from cache, False to retrieve from specified file name in *configurationName*</dd></dl>

#### Return Value
Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a><br />Cached configuration frame, or null if not available.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />