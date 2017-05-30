# DataListener.InitializeDataTimeout Property 
 

Gets or sets the time (in milliseconds) to wait for the <a href="P_GSF_Historian_DataListener_Data">Data</a> to be initialized from the <a href="P_GSF_Historian_DataListener_Server">Server</a> on <a href="M_GSF_Historian_DataListener_Start">Start()</a>up.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(60000)]
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> InitializeDataTimeout { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(60000)>
Public Property InitializeDataTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(60000)]
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> InitializeDataTimeout {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/2cws2s9d" target="_blank">DefaultValueAttribute</a>(60000)>]
member InitializeDataTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_InitializeDataTimeout();
function set_InitializeDataTimeout(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not positive.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_DataListener">DataListener Class</a><br /><a href="N_GSF_Historian">GSF.Historian Namespace</a><br />