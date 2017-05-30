# SecurityHub.SIDToAccountName Method 
 

Gets account name for a given SID.

**Namespace:**&nbsp;<a href="N_GSF_Web_Security">GSF.Web.Security</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/jj890889" target="_blank">HubMethodNameAttribute</a>("sidToAccountName")]
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> SIDToAccountName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> sid
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/jj890889" target="_blank">HubMethodNameAttribute</a>("sidToAccountName")>
Public Function SIDToAccountName ( 
	sid As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/jj890889" target="_blank">HubMethodNameAttribute</a>(L"sidToAccountName")]
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ SIDToAccountName(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ sid
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/jj890889" target="_blank">HubMethodNameAttribute</a>("sidToAccountName")>]
member SIDToAccountName : 
        sid : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function SIDToAccountName(sid);
```


#### Parameters
&nbsp;<dl><dt>sid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />SID to convert to a account name.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Account name for a given SID.

## See Also


#### Reference
<a href="T_GSF_Web_Security_SecurityHub">SecurityHub Class</a><br /><a href="N_GSF_Web_Security">GSF.Web.Security Namespace</a><br />