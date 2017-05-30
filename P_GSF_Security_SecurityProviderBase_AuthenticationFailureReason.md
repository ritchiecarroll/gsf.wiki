# SecurityProviderBase.AuthenticationFailureReason Property 
 

Gets or allows derived classes to set an authentication failure reason.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> AuthenticationFailureReason { get; protected set; }
```

**VB**<br />
``` VB
Public Overridable Property AuthenticationFailureReason As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
	Get
	Protected Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ AuthenticationFailureReason {
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ get ();
	protected: void set (<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ value);
}
```

**F#**<br />
``` F#
abstract AuthenticationFailureReason : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
override AuthenticationFailureReason : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_AuthenticationFailureReason();
function set_AuthenticationFailureReason(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>

#### Implements
<a href="P_GSF_Security_ISecurityProvider_AuthenticationFailureReason">ISecurityProvider.AuthenticationFailureReason</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />