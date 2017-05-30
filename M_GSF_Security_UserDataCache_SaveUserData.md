# UserDataCache.SaveUserData Method 
 

Serializes the *userData* for the given *loginID* into the <a href="T_GSF_Security_UserDataCache">UserDataCache</a>.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SaveUserData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> loginID,
	<a href="T_GSF_Security_UserData">UserData</a> userData
)
```

**VB**<br />
``` VB
Public Sub SaveUserData ( 
	loginID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	userData As <a href="T_GSF_Security_UserData">UserData</a>
)
```

**C++**<br />
``` C++
public:
void SaveUserData(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ loginID, 
	<a href="T_GSF_Security_UserData">UserData</a>^ userData
)
```

**F#**<br />
``` F#
member SaveUserData : 
        loginID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        userData : <a href="T_GSF_Security_UserData">UserData</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SaveUserData(loginID, userData);
```


#### Parameters
&nbsp;<dl><dt>loginID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Login ID of associated <a href="T_GSF_Security_UserData">UserData</a> to retrieve.</dd><dt>userData</dt><dd>Type: <a href="T_GSF_Security_UserData">GSF.Security.UserData</a><br />Reference to <a href="T_GSF_Security_UserData">UserData</a> object to serialize into <a href="T_GSF_Security_UserDataCache">UserDataCache</a>.</dd></dl>

## Remarks

This will add an entry into the user data cache for *loginID* if it doesn't exist; otherwise existing entry will be updated.

Updates are automatically queued up for serialization so user does not need to call <a href="M_GSF_Security_UserDataCache_Save">Save()</a>.


## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />