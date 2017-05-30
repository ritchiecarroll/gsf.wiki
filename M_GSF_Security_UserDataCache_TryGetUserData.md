# UserDataCache.TryGetUserData Method 
 

Attempts to retrieve <a href="T_GSF_Security_UserData">UserData</a> for given *loginID*.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetUserData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> loginID,
	out <a href="T_GSF_Security_UserData">UserData</a> userData
)
```

**VB**<br />
``` VB
Public Function TryGetUserData ( 
	loginID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef userData As <a href="T_GSF_Security_UserData">UserData</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetUserData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] <a href="T_GSF_Security_UserData">UserData</a>^% userData
)
```

**F#**<br />
``` F#
member TryGetUserData : 
        loginID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        userData : <a href="T_GSF_Security_UserData">UserData</a> byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryGetUserData(loginID, userData);
```


#### Parameters
&nbsp;<dl><dt>loginID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Login ID of associated <a href="T_GSF_Security_UserData">UserData</a> to retrieve.</dd><dt>userData</dt><dd>Type: <a href="T_GSF_Security_UserData">GSF.Security.UserData</a><br />Reference to <a href="T_GSF_Security_UserData">UserData</a> object to populate if found.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if <a href="T_GSF_Security_UserData">UserData</a> for given *loginID* was retrieved; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />