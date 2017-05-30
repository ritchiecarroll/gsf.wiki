# ConfigurationCell Constructor (ConfigurationFrame, UInt64, LineFrequency)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ulong</a> idCode,
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">ULong</a>,
	nominalFrequency As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>
)
```

**C++**<br />
``` C++
public:
ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">unsigned long long</a> idCode, 
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">uint64</a> * 
        nominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> -> ConfigurationCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEE1344.ConfigurationCell = function(parent, idCode, nominalFrequency);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">GSF.PhasorProtocols.IEEE1344.ConfigurationFrame</a><br />The reference to parent <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationFrame">ConfigurationFrame</a> of this <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a>.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/06cf7918" target="_blank">System.UInt64</a><br />The numeric ID code for this <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a>.</dd><dt>nominalFrequency</dt><dd>Type: <a href="T_GSF_Units_EE_LineFrequency">GSF.Units.EE.LineFrequency</a><br />The nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of the <a href="T_GSF_PhasorProtocols_IEEE1344_FrequencyDefinition">FrequencyDefinition</a> of this <a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEE1344_ConfigurationCell">ConfigurationCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEEE1344_ConfigurationCell__ctor">ConfigurationCell Overload</a><br /><a href="N_GSF_PhasorProtocols_IEEE1344">GSF.PhasorProtocols.IEEE1344 Namespace</a><br />