# LogPublisher.MaxDistinctEventPublisherCount Property 
 

The maximum number of distinct events that this publisher can generate. (Default: 20)

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaxDistinctEventPublisherCount { get; set; }
```

**VB**<br />
``` VB
Public Property MaxDistinctEventPublisherCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> MaxDistinctEventPublisherCount {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value);
}
```

**F#**<br />
``` F#
member MaxDistinctEventPublisherCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_MaxDistinctEventPublisherCount();
function set_MaxDistinctEventPublisherCount(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
Since message suppression and collection occurs at the event name level, it is important to have only a few distinct message types. This is the limit so misapplication of this publisher will not cause memory impacts on the system. It is recommended to keep the event name as a fixed string and not report any other meta data with the event.

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogPublisher">LogPublisher Class</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />