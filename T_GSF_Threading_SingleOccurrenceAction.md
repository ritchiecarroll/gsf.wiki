# SingleOccurrenceAction Class
 

A helper class that will properly coordinate any number of <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a>s from different threads.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.SingleOccurrenceAction<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SingleOccurrenceAction
```

**VB**<br />
``` VB
Public Class SingleOccurrenceAction
```

**C++**<br />
``` C++
public ref class SingleOccurrenceAction
```

**F#**<br />
``` F#
type SingleOccurrenceAction =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.SingleOccurrenceAction = function();

Type.createClass(
	'GSF.Threading.SingleOccurrenceAction');
```

The SingleOccurrenceAction type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction__ctor">SingleOccurrenceAction</a></td><td>
Initializes a new instance of the SingleOccurrenceAction class</td></tr></table>&nbsp;
<a href="#singleoccurrenceaction-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SingleOccurrenceAction_IsCallbackExecuting">IsCallbackExecuting</a></td><td>
Gets if the callback is executing</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SingleOccurrenceAction_IsCallbackPendingOnBlocks">IsCallbackPendingOnBlocks</a></td><td>
Gets if the signal action is currently pending. This means all future calls to TryBlockAction will fail.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SingleOccurrenceAction_IsSignalingCompleted">IsSignalingCompleted</a></td><td>
Gets if all actions associated with the signaling of this class is complete.</td></tr></table>&nbsp;
<a href="#singleoccurrenceaction-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction_BlockAction">BlockAction(Action, Action)</a></td><td>
Attempts to block this class from being signaled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction_BlockAction__1">BlockAction(T)(Func(T), Func(T))</a></td><td>
Attempts to block this class from being signaled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteAndWait">ExecuteAndWait</a></td><td>
Signals this class and waits for all blockers to exit before calling the .. If called concurrently, the calling thread blocks until the  completes. If called from within the , the function returns immediately. The same thread calling this method will always call the . Only one callback will be executed by this class and it will be the first one to call either <a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteWithoutWait">ExecuteWithoutWait(Action)</a> or <a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteAndWait">ExecuteAndWait(Action)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteWithoutWait">ExecuteWithoutWait</a></td><td>
Registers this callback to occur once all blocking call complete. This function will return immediately and the callback may or may not be run. Only one callback will be executed by this class and it will be the first one to call either <a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteWithoutWait">ExecuteWithoutWait(Action)</a> or <a href="M_GSF_Threading_SingleOccurrenceAction_ExecuteAndWait">ExecuteAndWait(Action)</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction_TryBlockAction">TryBlockAction(Action)</a></td><td>
Attempts to block this class from being signaled.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SingleOccurrenceAction_TryBlockAction_1">TryBlockAction(Boolean)</a></td><td>
Attempts to block this class from being signaled. Be sure to call within a using block.</td></tr></table>&nbsp;
<a href="#singleoccurrenceaction-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#singleoccurrenceaction-class">Back to Top</a>

## Remarks
This class is commonly used to properly coordinate the disposal of object. Remarks: Adapted from GSF.Threading.ReaderWriterSpinLock

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />