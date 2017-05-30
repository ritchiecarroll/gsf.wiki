# IClientSubscriptionExtensions Class
 

Defines static extension functions for <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a> implementations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Transport.IClientSubscriptionExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class IClientSubscriptionExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class IClientSubscriptionExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class IClientSubscriptionExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type IClientSubscriptionExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.IClientSubscriptionExtensions = function();

Type.createClass(
	'GSF.TimeSeries.Transport.IClientSubscriptionExtensions');
```

The IClientSubscriptionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession</a></td><td>
Returns a new temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> for a <a href="T_GSF_TimeSeries_Transport_IClientSubscription">IClientSubscription</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_DisposeTemporalSession">DisposeTemporalSession</a></td><td>
Disposes a temporal <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a> created using <a href="M_GSF_TimeSeries_Transport_IClientSubscriptionExtensions_CreateTemporalSession">CreateTemporalSession(IClientSubscription)</a>.</td></tr></table>&nbsp;
<a href="#iclientsubscriptionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />