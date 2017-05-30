# PhasorDefinition Constructor (ConfigurationCell, Int32, String)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PhasorDefinition(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> entryValue
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>,
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	entryValue As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
PhasorDefinition(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ entryValue
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> * 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        entryValue : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> PhasorDefinition
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.PhasorDefinition = function(parent, index, entryValue);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">GSF.PhasorProtocols.BPAPDCstream.ConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConfigurationCell">ConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a>.</dd><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of phasor within INI based configuration file.</dd><dt>entryValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The entry value from the INI based configuration file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition__ctor">PhasorDefinition Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />