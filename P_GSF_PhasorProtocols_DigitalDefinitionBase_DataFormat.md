# DigitalDefinitionBase.DataFormat Property 
 

Gets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> of this <a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override sealed <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> DataFormat { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides NotOverridable ReadOnly Property DataFormat As <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> DataFormat {
	<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> get () override sealed;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract DataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override DataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_DataFormat();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelDefinition_DataFormat">IChannelDefinition.DataFormat</a><br /><a href="P_GSF_PhasorProtocols_IChannelDefinition_DataFormat">IChannelDefinition.DataFormat</a><br />

## Remarks
Data format for digital values will always be <a href="T_GSF_PhasorProtocols_DataFormat">FixedInteger</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_DigitalDefinitionBase">DigitalDefinitionBase Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />