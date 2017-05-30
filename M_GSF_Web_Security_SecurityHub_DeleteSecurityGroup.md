# SecurityHub.DeleteSecurityGroup Method 
 

Deletes security group.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.DeleteRecord)]
public void DeleteSecurityGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> id
)
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>
<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(GetType(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.DeleteRecord)>
Public Sub DeleteSecurityGroup ( 
	id As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
)
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>(L"Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>::DeleteRecord)]
void DeleteSecurityGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> id
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>]
[<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.DeleteRecord)>]
member DeleteSecurityGroup : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function DeleteSecurityGroup(id);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Unique ID of security group.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />