# DataFrame Constructor (Ticks, ConfigurationFrame1)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEEC37_118_DataFrame">DataFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> configurationFrame
)
```

**VB**<br />
``` VB
Public Sub New ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	configurationFrame As <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>
)
```

**C++**<br />
``` C++
public:
DataFrame(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a>^ configurationFrame
)
```

**F#**<br />
``` F#
new : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        configurationFrame : <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">ConfigurationFrame1</a> -> DataFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEEC37_118.DataFrame = function(timestamp, configurationFrame);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />The exact timestamp, in <a href="T_GSF_Ticks">Ticks</a>, of the data represented by this <a href="T_GSF_PhasorProtocols_IEEEC37_118_DataFrame">DataFrame</a>.</dd><dt>configurationFrame</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEEC37_118_ConfigurationFrame1">GSF.PhasorProtocols.IEEEC37_118.ConfigurationFrame1</a><br />The <a href="P_GSF_PhasorProtocols_IEEEC37_118_DataFrame_ConfigurationFrame">ConfigurationFrame</a> associated with this <a href="T_GSF_PhasorProtocols_IEEEC37_118_DataFrame">DataFrame</a>.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an IEEE C37.118 data frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_DataFrame">DataFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEEC37_118_DataFrame__ctor">DataFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />