# SecurityHub.QueryUserAccountByName Method 
 

Finds the specified user account record by SID or database account name.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Security_Model_UserAccount">UserAccount</a> QueryUserAccountByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> accountName
)
```

**VB**<br />
``` VB
Public Function QueryUserAccountByName ( 
	accountName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Security_Model_UserAccount">UserAccount</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Security_Model_UserAccount">UserAccount</a>^ QueryUserAccountByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ accountName
)
```

**F#**<br />
``` F#
member QueryUserAccountByName : 
        accountName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Security_Model_UserAccount">UserAccount</a> 

```

**JavaScript**<br />
``` JavaScript
function QueryUserAccountByName(accountName);
```


#### Parameters
&nbsp;<dl><dt>accountName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />SID or database account name of requested user.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_Model_UserAccount">UserAccount</a><br />Specified user account record.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />