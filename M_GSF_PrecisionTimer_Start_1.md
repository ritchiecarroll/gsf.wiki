# PrecisionTimer.Start Method (EventArgs)
 

Starts the <a href="T_GSF_PrecisionTimer">PrecisionTimer</a> with the specified <a href="P_GSF_PrecisionTimer_EventArgs">EventArgs</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Start(
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> userArgs
)
```

**VB**<br />
``` VB
Public Sub Start ( 
	userArgs As <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>
)
```

**C++**<br />
``` C++
public:
void Start(
	<a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>^ userArgs
)
```

**F#**<br />
``` F#
member Start : 
        userArgs : <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Start(userArgs);
```


#### Parameters
&nbsp;<dl><dt>userArgs</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">System.EventArgs</a><br />User defined event arguments to pass into raised <a href="T_GSF_Ticks">Ticks</a> event.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/y31w16ca" target="_blank">ObjectDisposedException</a></td><td>The timer has already been disposed.</td></tr><tr><td><a href="T_GSF_TimerStartException">TimerStartException</a></td><td>The timer failed to start.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_PrecisionTimer">PrecisionTimer Class</a><br /><a href="Overload_GSF_PrecisionTimer_Start">Start Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />