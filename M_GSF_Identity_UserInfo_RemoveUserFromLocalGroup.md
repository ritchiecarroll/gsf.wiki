# UserInfo.RemoveUserFromLocalGroup Method 
 

Removes an existing user from the specified local *groupName*.

**Namespace:**&nbsp;<a href="N_GSF_Identity">GSF.Identity</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RemoveUserFromLocalGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> groupName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> userName
)
```

**VB**<br />
``` VB
Public Shared Function RemoveUserFromLocalGroup ( 
	groupName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	userName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RemoveUserFromLocalGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ groupName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ userName
)
```

**F#**<br />
``` F#
static member RemoveUserFromLocalGroup : 
        groupName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        userName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Identity.UserInfo.RemoveUserFromLocalGroup = function(groupName, userName);
```


#### Parameters
&nbsp;<dl><dt>groupName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Group name to remove local user from.</dd><dt>userName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Existing local user name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if user was removed from local group; otherwise, `false` meaning user did not exist in group.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>*groupName* or *userName* was `null`.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>No *groupName* or *userName* was specified.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Could not remove user from local group.</td></tr></table>

## Remarks
This function will handle Windows service virtual accounts by specifying the complete virtual account name, such as `@"NT SERVICE\MyService"`, as the *userName*. This function can also remove Active Directory user accounts and groups from the local group the when the *userName* is prefixed with a domain name and a backslash "\".

## See Also


#### Reference
<a href="T_GSF_Identity_UserInfo">UserInfo Class</a><br /><a href="N_GSF_Identity">GSF.Identity Namespace</a><br />