# SecurityGroup.UpdatedBy Property 
 

Updated by field.

**Namespace:**&nbsp;<a href="N_GSF_Security_Model">GSF.Security.Model</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)]
[<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("this.CreatedBy", EvaluationOrder = 1)]
[<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>("UserInfo.CurrentUserID")]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> UpdatedBy { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)>
<<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("this.CreatedBy", EvaluationOrder := 1)>
<<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>("UserInfo.CurrentUserID")>
Public Property UpdatedBy As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)]
[<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>(L"this.CreatedBy", EvaluationOrder = 1)]
[<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>(L"UserInfo.CurrentUserID")]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ UpdatedBy {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/cc679203" target="_blank">RequiredAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)>]
[<<a href="T_GSF_ComponentModel_DefaultValueExpressionAttribute">DefaultValueExpressionAttribute</a>("this.CreatedBy", EvaluationOrder = 1)>]
[<<a href="T_GSF_ComponentModel_UpdateValueExpressionAttribute">UpdateValueExpressionAttribute</a>("UserInfo.CurrentUserID")>]
member UpdatedBy : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UpdatedBy();
function set_UpdatedBy(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup Class</a><br /><a href="N_GSF_Security_Model">GSF.Security.Model Namespace</a><br />