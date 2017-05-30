# DigitalDefinitionBase.ScalingValue Property 
 

Gets or sets the integer scaling value of this <a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override sealed <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> ScalingValue { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides NotOverridable Property ScalingValue As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> ScalingValue {
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> get () override sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> value) override sealed;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract ScalingValue : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override ScalingValue : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ScalingValue();
function set_ScalingValue(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalingValue">IChannelDefinition.ScalingValue</a><br /><a href="P_GSF_PhasorProtocols_IChannelDefinition_ScalingValue">IChannelDefinition.ScalingValue</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/6byb74h9" target="_blank">NotImplementedException</a></td><td>Digital values represent bit flags and thus are not scaled.</td></tr></table>

## Remarks
Scaling value for digital values will always be 1; assigning a value other than 1 will thrown an exception.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />