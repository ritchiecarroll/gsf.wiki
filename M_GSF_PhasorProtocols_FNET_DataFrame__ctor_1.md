# DataFrame Constructor (Ticks, ConfigurationFrame, UInt32)
 

Creates a new <a href="T_GSF_PhasorProtocols_FNET_DataFrame">DataFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a> configurationFrame,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> sampleIndex
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a>,
	sampleIndex As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
)
```

**C++**<br />
``` C++
public:
DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a>^ configurationFrame, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> sampleIndex
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">ConfigurationFrame</a> * 
        sampleIndex : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> DataFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FNET.DataFrame = function(timestamp, configurationFrame, sampleIndex);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_FNET_DataFrame">DataFrame</a>.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_FNET_ConfigurationFrame">GSF.PhasorProtocols.FNET.ConfigurationFrame</a><br />The <a href="P_GSF_PhasorProtocols_FNET_DataFrame_ConfigurationFrame">ConfigurationFrame</a> associated with this <a href="T_GSF_PhasorProtocols_FNET_DataFrame">DataFrame</a>.</dd><dt>sampleIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The sample index of this <a href="T_GSF_PhasorProtocols_FNET_DataFrame">DataFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate a F-NET data frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_DataFrame">DataFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_FNET_DataFrame__ctor">DataFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />