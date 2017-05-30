# LdapSecurityProvider.RefreshData Method 
 

Refreshes the <a href="T_GSF_Security_UserData">UserData</a> from the backend data store.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RefreshData()
```

**VB**<br />
``` VB
Public Overrides Function RefreshData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RefreshData() override
```

**F#**<br />
``` F#
abstract RefreshData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override RefreshData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function RefreshData();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> is refreshed, otherwise false.

#### Implements
<a href="M_GSF_Security_ISecurityProvider_RefreshData">ISecurityProvider.RefreshData()</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider Class</a><br /><a href="Overload_GSF_Security_LdapSecurityProvider_RefreshData">RefreshData Overload</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />