# DataCell.AnalogValues Property 
 

Gets <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a> of this <a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)]
public override <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a> AnalogValues { get; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>
Public Overrides ReadOnly Property AnalogValues As <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a>
	Get
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>::Never)]
virtual property <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a>^ AnalogValues {
	<a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a>^ get () override;
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
abstract AnalogValues : <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a> with get
[<<a href="http://msdn2.microsoft.com/en-us/library/8a045wyx" target="_blank">EditorBrowsableAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/3adcxf3z" target="_blank">EditorBrowsableState</a>.Never)>]
override AnalogValues : <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_AnalogValues();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_AnalogValueCollection">AnalogValueCollection</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IDataCell_AnalogValues">IDataCell.AnalogValues</a><br />

## Remarks
SEL Fast Message doesn't define any analog values.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_DataCell">DataCell Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />