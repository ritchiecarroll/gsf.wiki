# FrequencyValueBase Constructor (IDataCell, IFrequencyDefinition, Double, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected FrequencyValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> frequencyDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dfdt
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>,
	frequencyDefinition As <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>,
	frequency As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	dfdt As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
protected:
FrequencyValueBase(
	<a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a>^ frequencyDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dfdt
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> * 
        frequencyDefinition : <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> * 
        frequency : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        dfdt : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> FrequencyValueBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FrequencyValueBase = function(parent, frequencyDefinition, frequency, dfdt);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IDataCell">GSF.PhasorProtocols.IDataCell</a><br />The <a href="T_GSF_PhasorProtocols_IDataCell">IDataCell</a> parent of this <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a>.</dd><dt>frequencyDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">GSF.PhasorProtocols.IFrequencyDefinition</a><br />The <a href="T_GSF_PhasorProtocols_IFrequencyDefinition">IFrequencyDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a>.</dd><dt>frequency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The floating point value that represents this <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a>.</dd><dt>dfdt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The floating point value that represents the change in this <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a> over time.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_FrequencyValueBase__ctor">FrequencyValueBase Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />