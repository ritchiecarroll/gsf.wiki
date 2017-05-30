# UserInfo.FullName Property 
 

Gets the Full Name of the user.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> FullName { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property FullName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ FullName {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
}
```

**F#**<br />
``` F#
member FullName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_FullName();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
Returns the concatenation of <a href="P_GSF_Identity_UserInfo_FirstName">FirstName</a>, <a href="P_GSF_Identity_UserInfo_MiddleInitial">MiddleInitial</a> and <a href="P_GSF_Identity_UserInfo_LastName">LastName</a> properties.

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />