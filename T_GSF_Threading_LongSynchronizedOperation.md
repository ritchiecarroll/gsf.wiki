# LongSynchronizedOperation Class
 

Represents a long-running synchronized operation that cannot run while it is already in progress.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Threading_SynchronizedOperationBase">GSF.Threading.SynchronizedOperationBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Threading.LongSynchronizedOperation<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class LongSynchronizedOperation : <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>
```

**VB**<br />
``` VB
Public Class LongSynchronizedOperation
	Inherits <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>
```

**C++**<br />
``` C++
public ref class LongSynchronizedOperation : public <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>
```

**F#**<br />
``` F#
type LongSynchronizedOperation =  
    class
        inherit <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.LongSynchronizedOperation = function();

Type.createClass(
	'GSF.Threading.LongSynchronizedOperation',
	<a href="T_GSF_Threading_SynchronizedOperationBase">GSF.Threading.SynchronizedOperationBase</a>);
```

The LongSynchronizedOperation type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LongSynchronizedOperation__ctor">LongSynchronizedOperation(Action)</a></td><td>
Creates a new instance of the LongSynchronizedOperation class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LongSynchronizedOperation__ctor_1">LongSynchronizedOperation(Action, Action(Exception))</a></td><td>
Creates a new instance of the LongSynchronizedOperation class.</td></tr></table>&nbsp;
<a href="#longsynchronizedoperation-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_LongSynchronizedOperation_IsBackground">IsBackground</a></td><td>
Gets or sets whether or not the thread executing the action is a background thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SynchronizedOperationBase_IsPending">IsPending</a></td><td>
Gets a value to indiate whether the synchronized operation has an additional operation that is pending execution after the currently running action has completed.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SynchronizedOperationBase_IsRunning">IsRunning</a></td><td>
Gets a value to indicate whether the synchronized operation is currently executing its action.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr></table>&nbsp;
<a href="#longsynchronizedoperation-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_ExecuteAction">ExecuteAction</a></td><td>
Executes the action once on the current thread.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Threading_LongSynchronizedOperation_ExecuteActionAsync">ExecuteActionAsync</a></td><td>
Executes the action on a separate thread.
 (Overrides <a href="M_GSF_Threading_SynchronizedOperationBase_ExecuteActionAsync">SynchronizedOperationBase.ExecuteActionAsync()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_Run">Run</a></td><td>
Executes the action on this thread or marks the operation as pending if the operation is already running.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_RunOnce">RunOnce</a></td><td>
Executes the action on this thread or marks the operation as pending if the operation is already running.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_RunOnceAsync">RunOnceAsync</a></td><td>
Executes the action on another thread or marks the operation as pending if the operation is already running.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_TryRun">TryRun</a></td><td>
Attempts to execute the action on this thread. Does nothing if the operation is already running.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_TryRunOnce">TryRunOnce</a></td><td>
Attempts to execute the action on this thread. Does nothing if the operation is already running.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SynchronizedOperationBase_TryRunOnceAsync">TryRunOnceAsync</a></td><td>
Attempts to execute the action on another thread. Does nothing if the operation is already running.
 (Inherited from <a href="T_GSF_Threading_SynchronizedOperationBase">SynchronizedOperationBase</a>.)</td></tr></table>&nbsp;
<a href="#longsynchronizedoperation-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#longsynchronizedoperation-class">Back to Top</a>

## Remarks
The action performed by the LongSynchronizedOperation is executed on its own dedicated thread when running the operation asynchronously. When running on its own thread, the action is executed in a tight loop until all pending operations have been completed. This type of synchronized operation should be preferred if operations may take a long time, block the thread, or put it to sleep. It is also recommended to prefer this type of operation if the speed of the operation is not critical or if completion of the operation is critical, such as when saving data to a file.

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />