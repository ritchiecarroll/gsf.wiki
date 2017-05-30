# IClientSubscriptionExtensions.CreateTemporalSession Method 
 

Returns a new temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> for a <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> CreateTemporalSession(
	this <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> clientSubscription
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function CreateTemporalSession ( 
	clientSubscription As <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>
) As <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>^ CreateTemporalSession(
	<a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>^ clientSubscription
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CreateTemporalSession : 
        clientSubscription : <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> -> <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.IClientSubscriptionExtensions.CreateTemporalSession = function(clientSubscription);
```


#### Parameters
&nbsp;<dl><dt>clientSubscription</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_IClientSubscription">GSF.TimeSeries.Transport.IClientSubscription</a><br /><a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> instance to create temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> for.</dd></dl>

#### Return Value
Type: <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a><br />New temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> for a <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_IClientSubscriptionExtensions">IClientSubscriptionExtensions Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />