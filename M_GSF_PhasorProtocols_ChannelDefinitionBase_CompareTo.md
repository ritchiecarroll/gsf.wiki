# ChannelDefinitionBase.CompareTo Method (IChannelDefinition)
 

Compares this instance to a specified <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> object and returns an indication of their relative values.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>^ other
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        other : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        other : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IChannelDefinition">GSF.PhasorProtocols.IChannelDefinition</a><br />A <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> object to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A signed number indicating the relative values of this instance and value. Returns less than zero if this instance is less than value, zero if this instance is equal to value, or greater than zero if this instance is greater than value.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelDefinitionBase">ChannelDefinitionBase Class</a><br /><a href="Overload_GSF_PhasorProtocols_ChannelDefinitionBase_CompareTo">CompareTo Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />