# DataSubscriber.UnsynchronizedSubscribe Method (UnsynchronizedSubscriptionInfo)
 

Subscribes (or re-subscribes) to a data publisher for an unsynchronized set of data points.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UnsynchronizedSubscribe(
	<a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">UnsynchronizedSubscriptionInfo</a> info
)
```

**VB**<br />
``` VB
Public Function UnsynchronizedSubscribe ( 
	info As <a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">UnsynchronizedSubscriptionInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> UnsynchronizedSubscribe(
	<a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">UnsynchronizedSubscriptionInfo</a>^ info
)
```

**F#**<br />
``` F#
member UnsynchronizedSubscribe : 
        info : <a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">UnsynchronizedSubscriptionInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function UnsynchronizedSubscribe(info);
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">GSF.TimeSeries.Transport.UnsynchronizedSubscriptionInfo</a><br />Configuration object that defines the subscription.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if subscribe transmission was successful; otherwise `false`.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber">DataSubscriber Class</a><br /><a href="Overload_GSF_TimeSeries_Transport_DataSubscriber_UnsynchronizedSubscribe">UnsynchronizedSubscribe Overload</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />