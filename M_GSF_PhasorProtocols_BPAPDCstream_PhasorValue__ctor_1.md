# PhasorValue Constructor (DataCell, PhasorDefinition, Double, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">PhasorValue</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PhasorValue(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a> phasorDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> real,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> imaginary
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a>,
	phasorDefinition As <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a>,
	real As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	imaginary As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
PhasorValue(
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a>^ phasorDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> real, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> imaginary
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> * 
        phasorDefinition : <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a> * 
        real : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        imaginary : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> PhasorValue
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.PhasorValue = function(parent, phasorDefinition, real, imaginary);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">GSF.PhasorProtocols.BPAPDCstream.DataCell</a><br />The <a href="T_GSF_PhasorProtocols_BPAPDCstream_DataCell">DataCell</a> parent of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">PhasorValue</a>.</dd><dt>phasorDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">GSF.PhasorProtocols.BPAPDCstream.PhasorDefinition</a><br />The <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorDefinition">PhasorDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">PhasorValue</a>.</dd><dt>real</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The real value of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">PhasorValue</a>.</dd><dt>imaginary</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The imaginary value of this <a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">PhasorValue</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_PhasorValue">PhasorValue Class</a><br /><a href="Overload_GSF_PhasorProtocols_BPAPDCstream_PhasorValue__ctor">PhasorValue Overload</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />