# AnalogDefinition Constructor (ConfigurationCell, String, UInt32, Double, AnalogType)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public AnalogDefinition(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> label,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> scale,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> offset,
	<a href="T_GSF_PhasorProtocols_AnalogType">AnalogType</a> type
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a>,
	label As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	scale As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	offset As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	type As <a href="T_GSF_PhasorProtocols_AnalogType">AnalogType</a>
)
```

**C++**<br />
``` C++
public:
AnalogDefinition(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ label, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> scale, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> offset, 
	<a href="T_GSF_PhasorProtocols_AnalogType">AnalogType</a> type
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a> * 
        label : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        scale : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        type : <a href="T_GSF_PhasorProtocols_AnalogType">AnalogType</a> -> AnalogDefinition
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.AnalogDefinition = function(parent, label, scale, offset, type);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">GSF.PhasorProtocols.IEC61850_90_5.ConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>.</dd><dt>label</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The label of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>.</dd><dt>scale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The integer scaling value of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>.</dd><dt>type</dt><dd>Type: <a href="T_GSF_PhasorProtocols_AnalogType">GSF.PhasorProtocols.AnalogType</a><br />The <a href="T_GSF_PhasorProtocols_AnalogType">AnalogType</a> of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition">AnalogDefinition Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_AnalogDefinition__ctor">AnalogDefinition Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />