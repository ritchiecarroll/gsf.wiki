# DataGapRecoverer.UseMillisecondResolution Property 
 

Gets or sets the flag that determines whether measurement timestamps use millisecond resolution. If false, time will be of <a href="T_GSF_Ticks">Ticks</a> resolution.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseMillisecondResolution { get; set; }
```

**VB**<br />
``` VB
Public Property UseMillisecondResolution As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UseMillisecondResolution {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> value);
}
```

**F#**<br />
``` F#
member UseMillisecondResolution : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_UseMillisecondResolution();
function set_UseMillisecondResolution(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
If the source and destination historians can handle timestamps at a greater than millisecond resolution then the UseMillisecondResolution can be set to `false` to ensure that a full resolution timestamp is delivered through the data recovery process. Setting this property to `true` allows the temporal subscription used in the data recovery process to conserve data transmission bandwidth since not as much space will be needed for a timestamp with only millisecond resolution.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataGapRecoverer">DataGapRecoverer Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />