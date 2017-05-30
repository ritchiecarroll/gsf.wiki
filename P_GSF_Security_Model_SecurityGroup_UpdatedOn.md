# SecurityGroup.UpdatedOn Property 
 

Updated on field.

**Namespace:**&nbsp;<a href="N_GSF_Security_Model">GSF.Security.Model</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("this.CreatedOn", EvaluationOrder = 1)]
[<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>("DateTime.UtcNow")]
public <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> UpdatedOn { get; set; }
```

**VB**<br />
``` VB
<<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("this.CreatedOn", EvaluationOrder := 1)>
<<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>("DateTime.UtcNow")>
Public Property UpdatedOn As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>(L"this.CreatedOn", EvaluationOrder = 1)]
[<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>(L"DateTime.UtcNow")]
property <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> UpdatedOn {
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value);
}
```

**F#**<br />
``` F#
[<<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("this.CreatedOn", EvaluationOrder = 1)>]
[<<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>("DateTime.UtcNow")>]
member UpdatedOn : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UpdatedOn();
function set_UpdatedOn(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>

## See Also


#### Reference
<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup Class</a><br /><a href="N_GSF_Security_Model">GSF.Security.Model Namespace</a><br />