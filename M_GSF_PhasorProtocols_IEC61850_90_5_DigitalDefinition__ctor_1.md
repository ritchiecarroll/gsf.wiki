# DigitalDefinition Constructor (ConfigurationCell, String, UInt16, UInt16)
 

Creates a new <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DigitalDefinition(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> label,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> normalStatus,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> validInputs
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a>,
	label As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	normalStatus As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	validInputs As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
)
```

**C++**<br />
``` C++
public:
DigitalDefinition(
	<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ label, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> normalStatus, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> validInputs
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a> * 
        label : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        normalStatus : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        validInputs : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> DigitalDefinition
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEC61850_90_5.DigitalDefinition = function(parent, label, normalStatus, validInputs);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">GSF.PhasorProtocols.IEC61850_90_5.ConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationCell">ConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition</a>.</dd><dt>label</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The label of this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition</a>.</dd><dt>normalStatus</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The normal status for this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition</a>.</dd><dt>validInputs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The valid input for this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition">DigitalDefinition Class</a><br /><a href="Overload_GSF_PhasorProtocols_IEC61850_90_5_DigitalDefinition__ctor">DigitalDefinition Overload</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />