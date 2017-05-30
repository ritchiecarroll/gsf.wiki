# ConfigurationFrame.Cache Method 
 

Serializes configuration frame to cache folder on an independent thread for later use (if needed).

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void Cache(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> configurationFrame,
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> exceptionHandler,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationName
)
```

**VB**<br />
``` VB
Public Shared Sub Cache ( 
	configurationFrame As <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>,
	exceptionHandler As <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>),
	configurationName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
static void Cache(
	<a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>^ configurationFrame, 
	<a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^>^ exceptionHandler, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationName
)
```

**F#**<br />
``` F#
static member Cache : 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a> * 
        exceptionHandler : <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action</a><<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>> * 
        configurationName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Anonymous.ConfigurationFrame.Cache = function(configurationFrame, exceptionHandler, configurationName);
```


#### Parameters
&nbsp;<dl><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationFrame">GSF.PhasorProtocols.IConfigurationFrame</a><br />Reference to <a href="T_GSF_PhasorProtocols_IConfigurationFrame">IConfigurationFrame</a>.</dd><dt>exceptionHandler</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">System.Action</a>(<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>)<br /><a href="http://msdn2.microsoft.com/en-us/library/018hxwa8" target="_blank">Action(T)</a> delegate to handle process exceptions.</dd><dt>configurationName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br /><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> representing the configuration name.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />