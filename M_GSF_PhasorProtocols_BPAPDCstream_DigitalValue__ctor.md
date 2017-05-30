# DigitalValue Constructor (DataCell, DigitalDefinition, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalValue">DigitalValue</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DigitalValue(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition</a> digitalDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> value
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a>,
	digitalDefinition As <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
DigitalValue(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition</a>^ digitalDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> value
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> * 
        digitalDefinition : <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> DigitalValue
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.DigitalValue = function(parent, digitalDefinition, value);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">GSF.PhasorProtocols.BPAPDCstream.DataCell</a><br />The <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> parent of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalValue">DigitalValue</a>.</dd><dt>digitalDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">GSF.PhasorProtocols.BPAPDCstream.DigitalDefinition</a><br />The <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalDefinition">DigitalDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalValue">DigitalValue</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The unsigned 16-bit integer value (composed of digital bits) that represents this <a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalValue">DigitalValue</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_DigitalValue">DigitalValue Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_DigitalValue__ctor">DigitalValue Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />