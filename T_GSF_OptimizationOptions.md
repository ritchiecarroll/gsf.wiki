# OptimizationOptions Class
 

This class will contain various optimizations that can be enabled in certain circumstances through the SystemSettings. Since this framework is used in many settings, for stability reasons, tradeoffs are made. This gives the users opportunities to enable/disable certain optimizations if for some reason they cause adverse effects on their system.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.OptimizationOptions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class OptimizationOptions
```

**VB**<br />
``` VB
Public NotInheritable Class OptimizationOptions
```

**C++**<br />
``` C++
public ref class OptimizationOptions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type OptimizationOptions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.OptimizationOptions = function();

Type.createClass(
	'GSF.OptimizationOptions');
```

The OptimizationOptions type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_DefaultRoutingMethod">DefaultRoutingMethod</a></td><td>
Specifies the desired routing method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_DisableAsyncQueueInProtocolParsing">DisableAsyncQueueInProtocolParsing</a></td><td>
Eliminates certain async queues in the phasor protocol parsing.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_EnableThreadPoolMonitoring">EnableThreadPoolMonitoring</a></td><td>
Specifies that threadpool monitoring will be enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_EnableThreadStackDumping">EnableThreadStackDumping</a></td><td>
Specifies that the threadpool monitor should also dump the stack trace of all thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_PreferDedicatedThreads">PreferDedicatedThreads</a></td><td>
Uses dedicated threads instead of LongSynchronizedOperations in certain cases.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_RoutingBatchSize">RoutingBatchSize</a></td><td>
Specifies the target number of measurements per batch operation.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_OptimizationOptions_RoutingLatency">RoutingLatency</a></td><td>
Specifies a routing latency if the routing method recgonizes this.</td></tr></table>&nbsp;
<a href="#optimizationoptions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />