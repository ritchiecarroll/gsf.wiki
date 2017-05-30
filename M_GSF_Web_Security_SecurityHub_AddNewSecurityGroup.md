# SecurityHub.AddNewSecurityGroup Method 
 

Adds a new security group.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.AddNewRecord)]
public void AddNewSecurityGroup(
	<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> record
)
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>
<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(GetType(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.AddNewRecord)>
Public Sub AddNewSecurityGroup ( 
	record As <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>
)
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>(L"Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>::AddNewRecord)]
void AddNewSecurityGroup(
	<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>^ record
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>]
[<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.AddNewRecord)>]
member AddNewSecurityGroup : 
        record : <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function AddNewSecurityGroup(record);
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_GSF_Security_Model_SecurityGroup">GSF.Security.Model.SecurityGroup</a><br />Security group model instance to add.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />