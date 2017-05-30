# FileClient.ReceiveInterval Property 
 

Gets or sets the number of milliseconds to pause before receiving (reading) the next available set of data.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)]
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ReceiveInterval { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>
Public Property ReceiveInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)]
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> ReceiveInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(-1)>]
member ReceiveInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_ReceiveInterval();
function set_ReceiveInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## Remarks
Set ReceiveInterval = -1 to receive (read) data continuously without pausing.

## See Also


#### Reference
<a href="T_GSF_Communication_FileClient">FileClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />