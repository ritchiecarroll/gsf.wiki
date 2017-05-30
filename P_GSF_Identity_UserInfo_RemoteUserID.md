# UserInfo.RemoteUserID Property 
 

Gets the <a href="P_GSF_Identity_UserInfo_LoginID">LoginID</a> of the remote web user.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> RemoteUserID { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property RemoteUserID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ RemoteUserID {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
}
```

**F#**<br />
``` F#
static member RemoteUserID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.get_RemoteUserID = function();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

## Remarks
The <a href="P_GSF_Identity_UserInfo_LoginID">LoginID</a> returned is that of the remote user accessing the web application. This is available only if the virtual directory hosting the web application is configured to use "Integrated Windows Authentication".

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />