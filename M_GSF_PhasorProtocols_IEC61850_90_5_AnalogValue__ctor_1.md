# AnalogValue Constructor (DataCell, AnalogDefinition, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogValue">AnalogValue</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AnalogValue(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCell">DataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a> analogDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCell">DataCell</a>,
	analogDefinition As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>,
	value As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
AnalogValue(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCell">DataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>^ analogDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCell">DataCell</a> * 
        analogDefinition : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a> * 
        value : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> AnalogValue
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.AnalogValue = function(parent, analogDefinition, value);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCell">GSF.PhasorProtocols.IEC61850_90_5.DataCell</a><br />The <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DataCell">DataCell</a> parent of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogValue">AnalogValue</a>.</dd><dt>analogDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">GSF.PhasorProtocols.IEC61850_90_5.AnalogDefinition</a><br />The <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogValue">AnalogValue</a>.</dd><dt>value</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The floating point value that represents this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogValue">AnalogValue</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogValue">AnalogValue Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_AnalogValue__ctor">AnalogValue Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />