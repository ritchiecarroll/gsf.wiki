# LdapSecurityProvider.UpdateData Method 
 

Updates the <a href="T_GSF_Security_UserData">UserData</a> in the backend data store.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UpdateData()
```

**VB**<br />
``` VB
Public Overrides Function UpdateData As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UpdateData() override
```

**F#**<br />
``` F#
abstract UpdateData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override UpdateData : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function UpdateData();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if <a href="T_GSF_Security_UserData">UserData</a> is updated, otherwise false.

#### Implements
<a href="M_GSF_Security_ISecurityProvider_UpdateData">ISecurityProvider.UpdateData()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/8a7a4e64" target="_blank">NotSupportedException</a></td><td>Always</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />