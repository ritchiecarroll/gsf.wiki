# Export.LastProcessTimestamp Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> of when the <a href="T_GSF_Historian_Exporters_Export">Export</a> was last processed.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>]
public <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> LastProcessTimestamp { get; set; }
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>
Public Property LastProcessTimestamp As <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>]
property <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> LastProcessTimestamp {
	<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> value);
}
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/8x0dc01z" target="_blank">XmlIgnoreAttribute</a>>]
member LastProcessTimestamp : <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_LastProcessTimestamp();
function set_LastProcessTimestamp(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>

## Remarks
LastProcessTimestamp will be <a href="http://msdn2.microsoft.com/en-us/library/9zf72w1a" target="_blank">MinValue</a> if the <a href="P_GSF_Historian_Exporters_Export_Type">Type</a> is <a href="T_GSF_Historian_Exporters_ExportType">RealTime</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Exporters_Export">Export Class</a><br /><a href="N_GSF_Historian_Exporters">GSF.Historian.Exporters Namespace</a><br />