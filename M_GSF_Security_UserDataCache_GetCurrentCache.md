# UserDataCache.GetCurrentCache Method 
 

Loads the <a href="T_GSF_Security_UserDataCache">UserDataCache</a> for the current local user.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Security_UserDataCache">UserDataCache</a> GetCurrentCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID
)
```

**VB**<br />
``` VB
Public Shared Function GetCurrentCache ( 
	providerID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Security_UserDataCache">UserDataCache</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Security_UserDataCache">UserDataCache</a>^ GetCurrentCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID
)
```

**F#**<br />
``` F#
static member GetCurrentCache : 
        providerID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Security_UserDataCache">UserDataCache</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.UserDataCache.GetCurrentCache = function(providerID);
```


#### Parameters
&nbsp;<dl><dt>providerID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Unique security provider ID used to distinguish cached user data that may be different based on provider.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_UserDataCache">UserDataCache</a><br />Loaded instance of the <a href="T_GSF_Security_UserDataCache">UserDataCache</a>.

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />