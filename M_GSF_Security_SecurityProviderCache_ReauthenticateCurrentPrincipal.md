# SecurityProviderCache.ReauthenticateCurrentPrincipal Method 
 

Attempts to reauthenticate the current thread principal after their provider has been removed from the cache.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ReauthenticateCurrentPrincipal()
```

**VB**<br />
``` VB
Public Shared Function ReauthenticateCurrentPrincipal As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> ReauthenticateCurrentPrincipal()
```

**F#**<br />
``` F#
static member ReauthenticateCurrentPrincipal : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Security.SecurityProviderCache.ReauthenticateCurrentPrincipal = function();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the user successfully reauthenticated; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderCache">SecurityProviderCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />