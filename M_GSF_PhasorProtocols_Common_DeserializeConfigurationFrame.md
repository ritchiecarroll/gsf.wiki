# Common.DeserializeConfigurationFrame Method (Stream)
 

Deserializes a configuration frame from an XML stream.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> DeserializeConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> configStream
)
```

**VB**<br />
``` VB
Public Shared Function DeserializeConfigurationFrame ( 
	configStream As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
) As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ DeserializeConfigurationFrame(
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ configStream
)
```

**F#**<br />
``` F#
static member DeserializeConfigurationFrame : 
        configStream : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Common.DeserializeConfigurationFrame = function(configStream);
```


#### Parameters
&nbsp;<dl><dt>configStream</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br /><a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> that contains an XML serialized configuration frame.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a><br />Deserialized <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Common">Common Class</a><br /><a href="Overload_GSF_PhasorProtocols_Common_DeserializeConfigurationFrame">DeserializeConfigurationFrame Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />