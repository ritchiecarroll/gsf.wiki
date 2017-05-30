# SecurityHub.UpdateUserAccount Method 
 

Updates user account.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.UpdateRecord)]
public void UpdateUserAccount(
	<a href="T_GSF_Security_Model_UserAccount">UserAccount</a> record
)
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>
<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(GetType(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.UpdateRecord)>
Public Sub UpdateUserAccount ( 
	record As <a href="T_GSF_Security_Model_UserAccount">UserAccount</a>
)
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>(L"Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>::UpdateRecord)]
void UpdateUserAccount(
	<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>^ record
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>]
[<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.UpdateRecord)>]
member UpdateUserAccount : 
        record : <a href="T_GSF_Security_Model_UserAccount">UserAccount</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateUserAccount(record);
```


#### Parameters
&nbsp;<dl><dt>record</dt><dd>Type: <a href="T_GSF_Security_Model_UserAccount">GSF.Security.Model.UserAccount</a><br />User account model instance to update.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />