# ConfigurationCell Constructor (ConfigurationFrame, UInt16, LineFrequency)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> idCode,
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency = <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>.Hz60
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>,
	idCode As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	Optional nominalFrequency As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> = <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>.Hz60
)
```

**C++**<br />
``` C++
public:
ConfigurationCell(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> idCode, 
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency = <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>::Hz60
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> * 
        idCode : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        ?nominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> 
(* Defaults:
        let _nominalFrequency = defaultArg nominalFrequency <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>.Hz60
*)
-> ConfigurationCell
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.ConfigurationCell = function(parent, idCode, nominalFrequency);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">GSF.PhasorProtocols.BPAPDCstream.ConfigurationFrame</a><br />The reference to parent <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationFrame">ConfigurationFrame</a> of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>.</dd><dt>idCode</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The numeric ID code for this <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>.</dd><dt>nominalFrequency (Optional)</dt><dd>Type: <a href="T_GSF_Units_EE_LineFrequency">GSF.Units.EE.LineFrequency</a><br />The nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of the <a href="P_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell_FrequencyDefinition">FrequencyDefinition</a> of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell__ctor">ConfigurationCell Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />