# DataSubscriber.SupportsTemporalProcessing Property 
 

Gets the flag indicating if this adapter supports temporal processing.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SupportsTemporalProcessing { get; }
```

**VB**<br />
``` VB
Public Overrides ReadOnly Property SupportsTemporalProcessing As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> SupportsTemporalProcessing {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () override;
}
```

**F#**<br />
``` F#
abstract SupportsTemporalProcessing : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override SupportsTemporalProcessing : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_SupportsTemporalProcessing();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_TimeSeries_Adapters_IAdapter_SupportsTemporalProcessing">IAdapter.SupportsTemporalProcessing</a><br />

## Remarks

Although the data subscriber provisions support for temporal processing by receiving historical data from a remote source, the adapter opens sockets and does not need to be engaged within an actual temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>, therefore this method normally returns `false` to make sure the adapter doesn't get instantiated within a temporal session.

Setting this to `true` means that a subscriber will be initialized within a temporal session to provide historical data from a remote source - this should only be enabled in cases where (1) there is no locally defined, e.g., in-process, historian that can already provide historical data for temporal sessions, and (2) a remote subscriber should be allowed to proxy temporal requests, e.g., those requested for data gap recovery, to an up-stream subscription. This is useful in cases where a primary data subscriber that has data gap recovery enabled can also allow a remote subscription to proxy in data gap recovery requests. It is recommended that remote data gap recovery request parameters be (1) either slightly looser than those of local system to reduce the possibility of duplicated recovery sessions for the same data loss, or (2) only enabled in the end-most system that most needs the recovered data, like a historian.


## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />