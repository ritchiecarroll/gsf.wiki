# TlsServer.EnabledSslProtocols Property 
 

Gets or sets a set of flags which determine the enabled <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>.Tls12)]
public <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a> EnabledSslProtocols { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>.Tls12)>
Public Property EnabledSslProtocols As <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>::Tls12)]
property <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a> EnabledSslProtocols {
	<a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(<a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>.Tls12)>]
member EnabledSslProtocols : <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_EnabledSslProtocols();
function set_EnabledSslProtocols(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/yx0zh807" target="_blank">SecurityException</a></td><td>Failed to write event log entry for security warning about use of less secure TLS/SSL protocols.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_TlsServer">TlsServer Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />