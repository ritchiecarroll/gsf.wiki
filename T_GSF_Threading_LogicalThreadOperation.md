# LogicalThreadOperation Class
 

Synchronized operation that executes on a logical thread.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.LogicalThreadOperation<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class LogicalThreadOperation
```

**VB**<br />
``` VB
Public Class LogicalThreadOperation
```

**C++**<br />
``` C++
public ref class LogicalThreadOperation
```

**F#**<br />
``` F#
type LogicalThreadOperation =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.LogicalThreadOperation = function();

Type.createClass(
	'GSF.Threading.LogicalThreadOperation');
```

The LogicalThreadOperation type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation__ctor">LogicalThreadOperation(LogicalThread, Action, Boolean)</a></td><td>
Creates a new instance of the LogicalThreadOperation class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation__ctor_1">LogicalThreadOperation(LogicalThread, Action, Int32, Boolean)</a></td><td>
Creates a new instance of the LogicalThreadOperation class.</td></tr></table>&nbsp;
<a href="#logicalthreadoperation-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_LogicalThreadOperation_AutoRunIfPending">AutoRunIfPending</a></td><td>
Gets flag that determines if <a href="M_GSF_Threading_LogicalThreadOperation_RunIfPending">RunIfPending()</a> will be called automatically.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_LogicalThreadOperation_IsPending">IsPending</a></td><td>
Gets a value to indicate whether the operation has an additional operation that is pending execution after the currently running operation has completed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_LogicalThreadOperation_IsRunning">IsRunning</a></td><td>
Gets a value to indicate whether the operation is currently executing actions.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_LogicalThreadOperation_Priority">Priority</a></td><td>
Gets or sets default priority for logical thread operation.</td></tr></table>&nbsp;
<a href="#logicalthreadoperation-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_ExecuteAction">ExecuteAction</a></td><td>
Executes an action once on the current thread.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_RequeueAction">RequeueAction</a></td><td>
If the operation is running, the action has yet to be executed, and the given priority level differs from the queued action's priority level, this method will requeue the action at the given priority level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_RunIfPending">RunIfPending</a></td><td>
Starts the operation over at the beginning if the operation is pending or sets the operation state back to not running so it can run again.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_RunOnce">RunOnce</a></td><td>
Executes the action on the current thread or marks the operation as pending if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_RunOnceAsync">RunOnceAsync</a></td><td>
Executes the action on another thread or marks the operation as pending if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_TryRunOnce">TryRunOnce</a></td><td>
Attempts to execute the action on the current thread. Does nothing if the operation is already running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_LogicalThreadOperation_TryRunOnceAsync">TryRunOnceAsync</a></td><td>
Attempts to execute the action on another thread. Does nothing if the operation is already running.</td></tr></table>&nbsp;
<a href="#logicalthreadoperation-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#logicalthreadoperation-class">Back to Top</a>

## Remarks
This synchronized operation optionally supports a different usage pattern which will allow for asynchronous loops and signals to be passed between threads throughout an operation. The following is an example of how to implement a simple asynchronous loop between two threads using this class. Note that when used, the pattern requires more diligence on the user's part for handling exceptions and signaling when the operation is complete: 
```
LogicalThread thread1 = new LogicalThread();
LogicalThread thread2 = new LogicalThread();

// Create logical thread operation with manually controlled call to RunIfPending
LogicalThreadOperation operation = new LogicalThreadOperation(thread1, DoOperation, false);

private void DoOperation()
{
    ExecuteOnThread1();
    thread2.Push(() => operation.ExecuteAction(() =>
    {
        ExecuteOnThread2();
        operation.RunIfPending();
    }));
});
```


## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />