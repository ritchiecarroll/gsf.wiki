# Export.LastProcessTime Property 
 

Gets or sets the <a href="T_GSF_Units_Time">Time</a> it took to process the <a href="T_GSF_Historian_Exporters_Export">Export</a> when it was last processed.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>]
public <a href="T_GSF_Units_Time">Time</a> LastProcessTime { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>
Public Property LastProcessTime As <a href="T_GSF_Units_Time">Time</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>]
property <a href="T_GSF_Units_Time">Time</a> LastProcessTime {
	<a href="T_GSF_Units_Time">Time</a> get ();
	void set (<a href="T_GSF_Units_Time">Time</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>]
member LastProcessTime : <a href="T_GSF_Units_Time">Time</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_LastProcessTime();
function set_LastProcessTime(value);
```


#### Property Value
Type: <a href="T_GSF_Units_Time">Time</a>

## Remarks
LastProcessTime will be zero if the <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> is <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_Export">Export Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />