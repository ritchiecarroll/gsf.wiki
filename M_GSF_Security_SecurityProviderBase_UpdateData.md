# SecurityProviderBase.UpdateData Method 
 

When overridden in a derived class, updates the <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> in the backend datastore.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UpdateData()
```

**VB**<br />
``` VB
Public MustOverride Function UpdateData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UpdateData() abstract
```

**F#**<br />
``` F#
abstract UpdateData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function UpdateData();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> is updated, otherwise false.

#### Implements
<a href="M_GSF_Security_ISecurityProvider_UpdateData">ISecurityProvider.UpdateData()</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />