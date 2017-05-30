# FrequencyValue Constructor (DataCell, FrequencyDefinition, Double, Double)
 

Creates a new <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FrequencyValue(
	<a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> parent,
	<a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a> frequencyDefinition,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dfdt
)
```

**VB**<br />
``` VB
Public Sub New ( 
	parent As <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a>,
	frequencyDefinition As <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a>,
	frequency As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	dfdt As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
)
```

**C++**<br />
``` C++
public:
FrequencyValue(
	<a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a>^ parent, 
	<a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a>^ frequencyDefinition, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> frequency, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> dfdt
)
```

**F#**<br />
``` F#
new : 
        parent : <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> * 
        frequencyDefinition : <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a> * 
        frequency : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        dfdt : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> -> FrequencyValue
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.FrequencyValue = function(parent, frequencyDefinition, frequency, dfdt);
```


#### Parameters
&nbsp;<dl><dt>parent</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">GSF.PhasorProtocols.SelFastMessage.DataCell</a><br />The <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a> parent of this <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue</a>.</dd><dt>frequencyDefinition</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">GSF.PhasorProtocols.SelFastMessage.FrequencyDefinition</a><br />The <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyDefinition">FrequencyDefinition</a> associated with this <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue</a>.</dd><dt>frequency</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The floating point value that represents this <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue</a>.</dd><dt>dfdt</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The floating point value that represents the change in this <a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue</a> over time.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_FrequencyValue">FrequencyValue Class</a><br /><a href="Overload_GSF_PhasorProtocols_SelFastMessage_FrequencyValue__ctor">FrequencyValue Overload</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />