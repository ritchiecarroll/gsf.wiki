# TlsClient.ValidPolicyErrors Property 
 

Gets or sets the set of valid policy errors when validating remote certificates.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>.None)]
public <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> ValidPolicyErrors { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>.None)>
Public Property ValidPolicyErrors As <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>::None)]
property <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> ValidPolicyErrors {
	<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>.None)>]
member ValidPolicyErrors : <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ValidPolicyErrors();
function set_ValidPolicyErrors(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms145055" target="_blank">SslPolicyErrors</a>

## See Also


#### Reference
<a href="T_GSF_Communication_TlsClient">TlsClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />