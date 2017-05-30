# FrequencyDefinitionBase Constructor (IConfigurationCell, String, UInt32, UInt32, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected FrequencyDefinitionBase(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> parent,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> label,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> scale,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> dfdtScale,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dfdtOffset
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>,
	label As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	scale As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	dfdtScale As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	dfdtOffset As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
protected:
FrequencyDefinitionBase(
	<a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a>^ parent, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ label, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> scale, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> dfdtScale, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dfdtOffset
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> * 
        label : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        scale : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        dfdtScale : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        dfdtOffset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> FrequencyDefinitionBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FrequencyDefinitionBase = function(parent, label, scale, dfdtScale, dfdtOffset);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IConfigurationCell">GSF.PhasorProtocols.IConfigurationCell</a><br />The <a href="T_GSF_PhasorProtocols_IConfigurationCell">IConfigurationCell</a> parent of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.</dd><dt>label</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The label of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.</dd><dt>scale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The integer scaling value of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.</dd><dt>dfdtScale</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />The df/dt scaling value of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.</dd><dt>dfdtOffset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The df/dt offset of this <a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrequencyDefinitionBase">FrequencyDefinitionBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_FrequencyDefinitionBase__ctor">FrequencyDefinitionBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />