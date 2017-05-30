# SubscriberRightsLookup Constructor 
 

Creates a new instance of the <a href="T_GSF_TimeSeries_Transport_SubscriberRightsLookup">SubscriberRightsLookup</a> class.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SubscriberRightsLookup(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> dataSource,
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subscriberID
)
```

**VB**<br />
``` VB
Public Sub New ( 
	dataSource As <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>,
	subscriberID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
)
```

**C++**<br />
``` C++
public:
SubscriberRightsLookup(
	<a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a>^ dataSource, 
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subscriberID
)
```

**F#**<br />
``` F#
new : 
        dataSource : <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">DataSet</a> * 
        subscriberID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> SubscriberRightsLookup
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SubscriberRightsLookup = function(dataSource, subscriberID);
```


#### Parameters
&nbsp;<dl><dt>dataSource</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bwy42y0e" target="_blank">System.Data.DataSet</a><br />The source of metadata providing the tables required by the rights logic.</dd><dt>subscriberID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />The ID of the subscriber whose rights are being looked up.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SubscriberRightsLookup">SubscriberRightsLookup Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />