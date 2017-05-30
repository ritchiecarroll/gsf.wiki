# PacketType2.Millisecond Property 
 

Gets or sets the millisecond-part of the time.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> Millisecond { get; set; }
```

**VB**<br />
``` VB
Public Property Millisecond As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> Millisecond {
	<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> value);
}
```

**F#**<br />
``` F#
member Millisecond : <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Millisecond();
function set_Millisecond(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value being assigned is not between 0 and 999.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketType2">PacketType2 Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />