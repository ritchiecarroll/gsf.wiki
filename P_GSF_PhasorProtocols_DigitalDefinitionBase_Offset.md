# DigitalDefinitionBase.Offset Property 
 

Gets or sets the offset of this <a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override sealed <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Offset { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides NotOverridable Property Offset As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> Offset {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get () override sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value) override sealed;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract Offset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override Offset : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Offset();
function set_Offset(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_Offset">IChannelDefinition.Offset</a><br /><a href="P_GSF_PhasorProtocols_IChannelDefinition_Offset">IChannelDefinition.Offset</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a></td><td>Digital values represent bit flags and thus do not support an offset.</td></tr></table>

## Remarks
Offset for digital values will always be 0; assigning a value other than 0 will thrown an exception.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />