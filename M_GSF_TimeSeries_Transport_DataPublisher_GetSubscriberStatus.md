# DataPublisher.GetSubscriberStatus Method 
 

Gets subscriber status for specified subscriber ID.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets subscriber status for client connection using its subscriber ID.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })]
public virtual <a href="http://msdn2.microsoft.com/en-us/library/dd387150" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> GetSubscriberStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subscriberID
)
```

**VB**<br />
``` VB
<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets subscriber status for client connection using its subscriber ID.", 
	New <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>() { ... })>
Public Overridable Function GetSubscriberStatus ( 
	subscriberID As <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/dd387150" target="_blank">Tuple</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
```

**C++**<br />
``` C++
public:
[<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>(L"Gets subscriber status for client connection using its subscriber ID.", 
	__gc new array<<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ { ... })]
virtual <a href="http://msdn2.microsoft.com/en-us/library/dd387150" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ GetSubscriberStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> subscriberID
)
```

**F#**<br />
``` F#
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets subscriber status for client connection using its subscriber ID.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
abstract GetSubscriberStatus : 
        subscriberID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd387150" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> 
[<<a href="T_GSF_TimeSeries_Adapters_AdapterCommandAttribute">AdapterCommandAttribute</a>("Gets subscriber status for client connection using its subscriber ID.", 
	new <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>[] { ... })>]
override GetSubscriberStatus : 
        subscriberID : <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd387150" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> 
```

**JavaScript**<br />
``` JavaScript
function GetSubscriberStatus(subscriberID);
```


#### Parameters
&nbsp;<dl><dt>subscriberID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />Guid based subscriber ID for client connection.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd387150" target="_blank">Tuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a>, <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />\[Missing <returns> documentation for "M:GSF.TimeSeries.Transport.DataPublisher.GetSubscriberStatus(System.Guid)"\]

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataPublisher">DataPublisher Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />