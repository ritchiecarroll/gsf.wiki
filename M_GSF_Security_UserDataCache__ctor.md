# UserDataCache Constructor (Int32)
 

Creates a new instance of the <a href="T_GSF_Security_UserDataCache">UserDataCache</a>.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public UserDataCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID = 0
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional providerID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0
)
```

**C++**<br />
``` C++
public:
UserDataCache(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID = 0
)
```

**F#**<br />
``` F#
new : 
        ?providerID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _providerID = defaultArg providerID 0
*)
-> UserDataCache
```

**JavaScript**<br />
``` JavaScript
GSF.Security.UserDataCache = function(providerID);
```


#### Parameters
&nbsp;<dl><dt>providerID (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Unique provider ID used to distinguish cached user data that may be different based on provider.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Security_UserDataCache">UserDataCache Class</a><br /><a href="Overload_GSF_Security_UserDataCache__ctor">UserDataCache Overload</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />