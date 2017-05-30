# SecurityHub.NewSecurityGroup Method 
 

Creates a new security group model instance.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.CreateNewRecord)]
public <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> NewSecurityGroup()
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>
<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(GetType(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.CreateNewRecord)>
Public Function NewSecurityGroup As <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>(L"Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>::CreateNewRecord)]
<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>^ NewSecurityGroup()
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>]
[<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.CreateNewRecord)>]
member NewSecurityGroup : unit -> <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> 

```

**JavaScript**<br />
``` JavaScript
function NewSecurityGroup();
```


#### Return Value
Type: <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a><br />A new security group model instance.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />