# ProcessQueueStatistics Structure
 

Represents the statistics of a <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public struct ProcessQueueStatistics
```

**VB**<br />
``` VB
Public Structure ProcessQueueStatistics
```

**C++**<br />
``` C++
public value class ProcessQueueStatistics
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ProcessQueueStatistics =  struct end
```

**JavaScript**<br />
``` JavaScript

```

The ProcessQueueStatistics type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2dts52z7" target="_blank">Equals</a></td><td>
Indicates whether this instance and a specified object are equal.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/y3509fc2" target="_blank">GetHashCode</a></td><td>
Returns the hash code for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/wb77sz3h" target="_blank">ToString</a></td><td>
Returns the fully qualified type name of this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aey3s293" target="_blank">ValueType</a>.)</td></tr></table>&nbsp;
<a href="#processqueuestatistics-structure">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_ActiveThreads">ActiveThreads</a></td><td>
Gets the current number of active threads.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_IsEnabled">IsEnabled</a></td><td>
Gets indicator that the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is currently enabled.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_IsProcessing">IsProcessing</a></td><td>
Gets indicator that the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> is actively processing items.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_ItemsBeingProcessed">ItemsBeingProcessed</a></td><td>
Gets the total number of items currently being processed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_ProcessingInterval">ProcessingInterval</a></td><td>
Gets the interval, in milliseconds, on which new items begin processing.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_ProcessingStyle">ProcessingStyle</a></td><td>
Gets the item <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., one at a time or many at once).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_ProcessTimeout">ProcessTimeout</a></td><td>
Gets the maximum time, in milliseconds, allowed for processing an item.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_QueueCount">QueueCount</a></td><td>
Gets the number of elements queued for processing in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a>.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the process <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> has been active.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_ThreadingMode">ThreadingMode</a></td><td>
Gets the current <a href="T_GSF_Collections_QueueThreadingMode">QueueThreadingMode</a> for the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> (i.e., synchronous or asynchronous).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Collections_ProcessQueueStatistics_TotalProcessedItems">TotalProcessedItems</a></td><td>
Gets the total number of items processed so far.</td></tr></table>&nbsp;
<a href="#processqueuestatistics-structure">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#processqueuestatistics-structure">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />