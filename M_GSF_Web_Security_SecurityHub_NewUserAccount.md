# SecurityHub.NewUserAccount Method 
 

Creates a new user account model instance.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.CreateNewRecord)]
public <a href="T_GSF_Security_Model_UserAccount">UserAccount</a> NewUserAccount()
```

**VB**<br />
``` VB
<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>
<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(GetType(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.CreateNewRecord)>
Public Function NewUserAccount As <a href="T_GSF_Security_Model_UserAccount">UserAccount</a>
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>(L"Administrator")]
[<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>::CreateNewRecord)]
<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>^ NewUserAccount()
```

**F#**<br />
``` F#
[<<a href="T_GSF_Web_Security_AuthorizeHubRoleAttribute">AuthorizeHubRoleAttribute</a>("Administrator")>]
[<<a href="T_GSF_Data_Model_RecordOperationAttribute">RecordOperationAttribute</a>(typeof(<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>), <a href="T_GSF_Data_Model_RecordOperation">RecordOperation</a>.CreateNewRecord)>]
member NewUserAccount : unit -> <a href="T_GSF_Security_Model_UserAccount">UserAccount</a> 

```

**JavaScript**<br />
``` JavaScript
function NewUserAccount();
```


#### Return Value
Type: <a href="T_GSF_Security_Model_UserAccount">UserAccount</a><br />A new user account model instance.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />