# SecurityProviderBase.SecurePassword Property 
 

Gets or sets the password as a <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>.

**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> SecurePassword { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property SecurePassword As <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>^ SecurePassword {
	<a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>^ get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>^ value);
}
```

**F#**<br />
``` F#
abstract SecurePassword : <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> with get, set
override SecurePassword : <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_SecurePassword();
function set_SecurePassword(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/7kt014s1" target="_blank">SecureString</a>

#### Implements
<a href="P_GSF_Security_ISecurityProvider_SecurePassword">ISecurityProvider.SecurePassword</a><br />

## See Also


#### Reference
<a href="T_GSF_Security_SecurityProviderBase">SecurityProviderBase Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />