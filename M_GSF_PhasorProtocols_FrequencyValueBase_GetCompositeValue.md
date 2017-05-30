# FrequencyValueBase.GetCompositeValue Method 
 

Gets the specified composite value of this <a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetCompositeValue(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
)
```

**VB**<br />
``` VB
Public Overrides Function GetCompositeValue ( 
	index As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> GetCompositeValue(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> index
) override
```

**F#**<br />
``` F#
abstract GetCompositeValue : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
override GetCompositeValue : 
        index : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> 
```

**JavaScript**<br />
``` JavaScript
function GetCompositeValue(index);
```


#### Parameters
&nbsp;<dl><dt>index</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index of composite value to retrieve.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> representing the composite value.

#### Implements
<a href="M_GSF_PhasorProtocols_IChannelValue_1_GetCompositeValue">IChannelValue(T).GetCompositeValue(Int32)</a><br /><a href="M_GSF_PhasorProtocols_IChannelValue_1_GetCompositeValue">IChannelValue(T).GetCompositeValue(Int32)</a><br />

## Remarks
Some <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a> implementations can contain more than one value, this method is used to abstractly expose each value.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrequencyValueBase">FrequencyValueBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />