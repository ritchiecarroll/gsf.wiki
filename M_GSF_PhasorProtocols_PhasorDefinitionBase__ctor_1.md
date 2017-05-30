# PhasorDefinitionBase Constructor (IConfigurationCell, String, UInt32, Double, PhasorType, IPhasorDefinition)
 

Creates a new <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected PhasorDefinitionBase(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> label,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> scale,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> offset,
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type,
	<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> voltageReference
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>,
	label As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	scale As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	offset As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	type As <a href="T_GSF_Units_EE_PhasorType">PhasorType</a>,
	voltageReference As <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>
)
```

**C++**<br />
``` C++
protected:
PhasorDefinitionBase(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ label, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> scale, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> offset, 
	<a href="T_GSF_Units_EE_PhasorType">PhasorType</a> type, 
	<a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a>^ voltageReference
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> * 
        label : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        scale : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        type : <a href="T_GSF_Units_EE_PhasorType">PhasorType</a> * 
        voltageReference : <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> -> PhasorDefinitionBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.PhasorDefinitionBase = function(parent, label, scale, offset, type, voltageReference);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.</dd><dt>label</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The label of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.</dd><dt>scale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The integer scaling value of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The offset of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.</dd><dt>type</dt><dd>Type: <a href="T_GSF_Units_EE_PhasorType">GSF.Units.EE.PhasorType</a><br />The <a href="P_GSF_PhasorProtocols_PhasorDefinitionBase_PhasorType">PhasorType</a> of this <a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase</a>.</dd><dt>voltageReference</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IPhasorDefinition">GSF.PhasorProtocols.IPhasorDefinition</a><br />The associated <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> that represents the voltage reference (if any).</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_PhasorDefinitionBase">PhasorDefinitionBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_PhasorDefinitionBase__ctor">PhasorDefinitionBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />