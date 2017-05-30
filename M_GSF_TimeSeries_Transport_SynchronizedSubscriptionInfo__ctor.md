# SynchronizedSubscriptionInfo Constructor 
 

Creates a new instance of the <a href="T_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo">SynchronizedSubscriptionInfo</a> class.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SynchronizedSubscriptionInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> remotelySynchronized,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond
)
```

**VB**<br />
``` VB
Public Sub New ( 
	remotelySynchronized As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	framesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
SynchronizedSubscriptionInfo(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> remotelySynchronized, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> framesPerSecond
)
```

**F#**<br />
``` F#
new : 
        remotelySynchronized : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        framesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> SynchronizedSubscriptionInfo
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SynchronizedSubscriptionInfo = function(remotelySynchronized, framesPerSecond);
```


#### Parameters
&nbsp;<dl><dt>remotelySynchronized</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines whether the subscription defined by this object is remotely synchronized or locally synchronized.</dd><dt>framesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Frame rate of the subscription in frames per second.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo">SynchronizedSubscriptionInfo Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />