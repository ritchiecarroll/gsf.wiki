# LogFile.FlushTimerInterval Property 
 

Gets or sets the number of seconds of inactivity before the <a href="T_GSF_IO_LogFile">LogFile</a> automatically flushes the file stream.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(10)]
public <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> FlushTimerInterval { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(10)>
Public Property FlushTimerInterval As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(10)]
property <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> FlushTimerInterval {
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(10)>]
member FlushTimerInterval : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_FlushTimerInterval();
function set_FlushTimerInterval(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>

## See Also


#### Reference
<a href="T_GSF_IO_LogFile">LogFile Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />