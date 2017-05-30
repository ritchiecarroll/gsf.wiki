# IClientSubscriptionExtensions.DisposeTemporalSession Method 
 

Disposes a temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> created using <a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession(IClientSubscription)</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void DisposeTemporalSession(
	this <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> adapter,
	ref <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> session
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub DisposeTemporalSession ( 
	adapter As <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>,
	ByRef session As <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void DisposeTemporalSession(
	<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>^ adapter, 
	<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>^% session
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member DisposeTemporalSession : 
        adapter : <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> * 
        session : <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> byref -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.IClientSubscriptionExtensions.DisposeTemporalSession = function(adapter, session);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_IClientSubscription">GSF.TimeSeries.Transport.IClientSubscription</a><br /><a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> source instance.</dd><dt>session</dt><dd>Type: <a href="T_GSF_TimeSeries_Adapters_IaonSession">GSF.TimeSeries.Adapters.IaonSession</a><br /><a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> instance to dispose.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_IClientSubscriptionExtensions">IClientSubscriptionExtensions Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />