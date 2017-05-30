# SecurityProviderBase.RefreshData Method 
 

When overridden in a derived class, refreshes the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> from the backend datastore.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RefreshData()
```

**VB**<br />
``` VB
Public MustOverride Function RefreshData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RefreshData() abstract
```

**F#**<br />
``` F#
abstract RefreshData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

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
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />