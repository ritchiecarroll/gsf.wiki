# DigitalDefinition Constructor (ConfigurationCell, String, UInt32)
 

Creates a new <a href="T_GSF_PhasorProtocols_Anonymous_DigitalDefinition">DigitalDefinition</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public DigitalDefinition(
	<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> label,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> maskValue
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a>,
	label As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	maskValue As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
)
```

**C++**<br />
``` C++
public:
DigitalDefinition(
	<a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ label, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> maskValue
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a> * 
        label : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        maskValue : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> DigitalDefinition
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Anonymous.DigitalDefinition = function(parent, label, maskValue);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">GSF.PhasorProtocols.Anonymous.ConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_Anonymous_ConfigurationCell">ConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_Anonymous_DigitalDefinition">DigitalDefinition</a>.</dd><dt>label</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The label of this <a href="T_GSF_PhasorProtocols_Anonymous_DigitalDefinition">DigitalDefinition</a>.</dd><dt>maskValue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The value of the digital mask made available in configuration frames.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Anonymous_DigitalDefinition">DigitalDefinition Class</a><br /><a href="Overload_GSF_PhasorProtocols_Anonymous_DigitalDefinition__ctor">DigitalDefinition Overload</a><br /><a href="N_GSF_PhasorProtocols_Anonymous">GSF.PhasorProtocols.Anonymous Namespace</a><br />