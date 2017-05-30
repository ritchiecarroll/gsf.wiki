# SecurityHub.QuerySecurityGroupByName Method 
 

Finds the specified security group record by SID or database account name.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> QuerySecurityGroupByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> accountName
)
```

**VB**<br />
``` VB
Public Function QuerySecurityGroupByName ( 
	accountName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>^ QuerySecurityGroupByName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ accountName
)
```

**F#**<br />
``` F#
member QuerySecurityGroupByName : 
        accountName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> 

```

**JavaScript**<br />
``` JavaScript
function QuerySecurityGroupByName(accountName);
```


#### Parameters
&nbsp;<dl><dt>accountName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />SID or database account name of requested group.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a><br />Specified security group record.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />