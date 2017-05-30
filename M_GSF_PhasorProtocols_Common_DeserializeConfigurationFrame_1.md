# Common.DeserializeConfigurationFrame Method (String)
 

Deserializes a configuration frame from an XML file.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> DeserializeConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configFileName
)
```

**VB**<br />
``` VB
Public Shared Function DeserializeConfigurationFrame ( 
	configFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ DeserializeConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configFileName
)
```

**F#**<br />
``` F#
static member DeserializeConfigurationFrame : 
        configFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Common.DeserializeConfigurationFrame = function(configFileName);
```


#### Parameters
&nbsp;<dl><dt>configFileName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Path and file name of XML configuration file.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a><br />Deserialized <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Common">Common Class</a><br /><a href="Overload_GSF_PhasorProtocols_Common_DeserializeConfigurationFrame">DeserializeConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />