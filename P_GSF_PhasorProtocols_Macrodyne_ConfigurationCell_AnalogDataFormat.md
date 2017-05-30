# ConfigurationCell.AnalogDataFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> for the <a href="T_GSF_PhasorProtocols_IAnalogDefinition">IAnalogDefinition</a> objects in the <a href="P_GSF_PhasorProtocols_ConfigurationCellBase_AnalogDefinitions">AnalogDefinitions</a> of this <a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCell">ConfigurationCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> AnalogDataFormat { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides Property AnalogDataFormat As <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> AnalogDataFormat {
	<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> get () override;
	void set (<a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> value) override;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract AnalogDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override AnalogDataFormat : <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_AnalogDataFormat();
function set_AnalogDataFormat(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_DataFormat">DataFormat</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IConfigurationCell_AnalogDataFormat">IConfigurationCell.AnalogDataFormat</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Macrodyne only supports scaled data.</td></tr></table>

## Remarks

Macrodyne doesn't define any analog values.

This property only supports scaled data; Macrodyne doesn't transport floating point values.


## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_ConfigurationCell">ConfigurationCell Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />