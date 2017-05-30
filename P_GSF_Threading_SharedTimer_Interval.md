# SharedTimer.Interval Property 
 

Gets or sets the interval at which to raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Interval { get; set; }
```

**VB**<br />
``` VB
Public Property Interval As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> Interval {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member Interval : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Interval();
function set_Interval(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />The time, in milliseconds, between <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> events.

## Remarks
The value must be greater than zero, and less than or equal to <a href="http://msdn2.microsoft.com/en-us/library/92chhbf3" target="_blank">MaxValue</a>. The default is 100 milliseconds.

## See Also


#### Reference
<a href="T_GSF_Threading_SharedTimer">SharedTimer Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />