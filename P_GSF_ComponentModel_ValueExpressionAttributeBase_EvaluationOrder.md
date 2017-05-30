# ValueExpressionAttributeBase.EvaluationOrder Property 
 

Gets or sets the numeric evaluation order for this expression. Defaults to zero.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> EvaluationOrder { get; set; }
```

**VB**<br />
``` VB
Public Property EvaluationOrder As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> EvaluationOrder {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract EvaluationOrder : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override EvaluationOrder : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_EvaluationOrder();
function set_EvaluationOrder(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_ComponentModel_IValueExpressionAttribute_EvaluationOrder">IValueExpressionAttribute.EvaluationOrder</a><br />

## Remarks

This is useful for providing an order of operations to evaluations of <a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase</a> attributes where one expression may be dependent on another. Note that properties are normally evaluated in the order in which they are defined in the class, but this is not guaranteed, using this attribute allows the order of evaluation to be changed.

When no EvaluationOrder is specified, the sort order for a property will be zero. Properties will be ordered numerically based on this value.

For any the <a href="P_GSF_ComponentModel_ValueExpressionAttributeBase_Expression">Expression</a> value that references the `this` keyword, a positive evaluation order will be required.

See <a href="M_GSF_ComponentModel_ValueExpressionParser_1_CreateInstance__1">CreateInstance(TExpressionScope)(IEnumerable(PropertyInfo), TypeRegistry)</a>.


## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionAttributeBase">ValueExpressionAttributeBase Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />