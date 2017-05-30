# ClientBase.MaxConnectionAttempts Property 
 

Gets or sets the maximum number of times the client will attempt to connect to the server.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaxConnectionAttempts { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>
Public Overridable Property MaxConnectionAttempts As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)]
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaxConnectionAttempts {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>]
abstract MaxConnectionAttempts : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>]
override MaxConnectionAttempts : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_MaxConnectionAttempts();
function set_MaxConnectionAttempts(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Communication_IClient_MaxConnectionAttempts">IClient.MaxConnectionAttempts</a><br />

## Remarks
Set MaxConnectionAttempts to -1 for infinite connection attempts.

## See Also


#### Reference
<a href="T_GSF_Communication_ClientBase">ClientBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />