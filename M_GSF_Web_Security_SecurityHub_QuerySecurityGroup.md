# SecurityHub.QuerySecurityGroup Method 
 

Finds the specified security group record.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> QuerySecurityGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> id
)
```

**VB**<br />
``` VB
Public Function QuerySecurityGroup ( 
	id As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a>^ QuerySecurityGroup(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> id
)
```

**F#**<br />
``` F#
member QuerySecurityGroup : 
        id : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a> 

```

**JavaScript**<br />
``` JavaScript
function QuerySecurityGroup(id);
```


#### Parameters
&nbsp;<dl><dt>id</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />ID of requested group.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Security_Model_SecurityGroup">SecurityGroup</a><br />Specified security group record.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />