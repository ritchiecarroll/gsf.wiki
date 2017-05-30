# UserAccount.FirstName Property 
 

First name field - for DB authentication only.

**Namespace:**&nbsp;<a href="N_GSF_Security_Model">GSF.Security.Model</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_ComponentModel_DataAnnotations_LabelAttribute">LabelAttribute</a>("First Name")]
[<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)]
[<a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a>]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> FirstName { get; set; }
```

**VB**<br />
``` VB
<<a href="T_GSF_ComponentModel_DataAnnotations_LabelAttribute">LabelAttribute</a>("First Name")>
<<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)>
<<a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a>>
Public Property FirstName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_ComponentModel_DataAnnotations_LabelAttribute">LabelAttribute</a>(L"First Name")]
[<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)]
[<a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a>]
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ FirstName {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
[<<a href="T_GSF_ComponentModel_DataAnnotations_LabelAttribute">LabelAttribute</a>("First Name")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/cc679251" target="_blank">StringLengthAttribute</a>(200)>]
[<<a href="T_GSF_Data_Model_SearchableAttribute">SearchableAttribute</a>>]
member FirstName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FirstName();
function set_FirstName(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## See Also


#### Reference
<a href="T_GSF_Security_Model_UserAccount">UserAccount Class</a><br /><a href="N_GSF_Security_Model">GSF.Security.Model Namespace</a><br />