# DataFrame Constructor (Ticks, ConfigurationFrame)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> configurationFrame
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>
)
```

**C++**<br />
``` C++
public:
DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>^ configurationFrame
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> -> DataFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.DataFrame = function(timestamp, configurationFrame);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a>.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">GSF.PhasorProtocols.IEEE1344.ConfigurationFrame</a><br />The <a href="P_GSF_PhasorProtocols_IEEE1344_DataFrame_ConfigurationFrame">ConfigurationFrame</a> associated with this <a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an IEEE 1344 data frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_DataFrame">DataFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEE1344_DataFrame__ctor">DataFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />