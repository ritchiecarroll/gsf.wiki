# LdapSecurityProvider.RefreshData Method (List(String), Int32)
 

Refreshes the <a href="T_GSF_Security_UserData">UserData</a> from the backend data store loading user groups into desired collection.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RefreshData(
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> groupCollection,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID
)
```

**VB**<br />
``` VB
Protected Overridable Function RefreshData ( 
	groupCollection As <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>),
	providerID As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> RefreshData(
	<a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ groupCollection, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> providerID
)
```

**F#**<br />
``` F#
abstract RefreshData : 
        groupCollection : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        providerID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override RefreshData : 
        groupCollection : <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> * 
        providerID : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function RefreshData(groupCollection, providerID);
```


#### Parameters
&nbsp;<dl><dt>groupCollection</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">System.Collections.Generic.List</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Target collection for user groups.</dd><dt>providerID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Unique provider ID used to distinguish cached user data that may be different based on provider.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if <a href="P_GSF_Security_SecurityProviderBase_UserData">UserData</a> is refreshed, otherwise false.

## See Also


#### Reference
<a href="T_GSF_Security_LdapSecurityProvider">LdapSecurityProvider Class</a><br /><a href="Overload_GSF_Security_LdapSecurityProvider_RefreshData">RefreshData Overload</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />