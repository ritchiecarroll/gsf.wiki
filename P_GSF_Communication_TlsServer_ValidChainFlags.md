# TlsServer.ValidChainFlags Property 
 

Gets or sets the set of valid chain flags used when validating remote certificates.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a>.NoError)]
public <a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a> ValidChainFlags { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a>.NoError)>
Public Property ValidChainFlags As <a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a>::NoError)]
property <a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a> ValidChainFlags {
	<a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a>.NoError)>]
member ValidChainFlags : <a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ValidChainFlags();
function set_ValidChainFlags(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/37k1shhy" target="_blank">X509ChainStatusFlags</a>

## See Also


#### Reference
<a href="T_GSF_Communication_TlsServer">TlsServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />