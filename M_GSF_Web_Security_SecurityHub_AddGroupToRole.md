# SecurityHub.AddGroupToRole Method 
 

Adds group to a role.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")]
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AddGroupToRole(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> groupID,
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> roleID
)
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>
Public Function AddGroupToRole ( 
	groupID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>,
	roleID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>(L"Administrator")]
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AddGroupToRole(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> groupID, 
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> roleID
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>]
member AddGroupToRole : 
        groupID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> * 
        roleID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function AddGroupToRole(groupID, roleID);
```


#### Parameters
&nbsp;<dl><dt>groupID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Group ID value.</dd><dt>roleID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Role ID value.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if group was added; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />