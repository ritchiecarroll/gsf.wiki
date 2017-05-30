# TypeConvertedValueExpressionAttribute.ReturnType Property 
 

Gets the return <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> for this <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a>.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> ReturnType { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property ReturnType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ ReturnType {
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ get ();
}
```

**F#**<br />
``` F#
member ReturnType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_ReturnType();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>

## Remarks
When value is `null`, the <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a> will be pre-parsed in an attempt to auto-derive the return type. Note that when using this attribute, it often will be necessary to assign the current TypeRegistry so that the parser will have access to needed symbols. If the expression's return type is known in advance, it is optimal to provide it in the attribute constructor.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_TypeConvertedValueExpressionAttribute">TypeConvertedValueExpressionAttribute Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />