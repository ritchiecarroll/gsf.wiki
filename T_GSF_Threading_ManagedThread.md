# ManagedThread Class
 

Defines a managed thread


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.ManagedThread<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class ManagedThread
```

**VB**<br />
``` VB
Public NotInheritable Class ManagedThread
```

**C++**<br />
``` C++
public ref class ManagedThread sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type ManagedThread =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.ManagedThread = function();

Type.createClass(
	'GSF.Threading.ManagedThread');
```

The ManagedThread type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread__ctor_1">ManagedThread(ParameterizedThreadStart)</a></td><td>
Initializes a new instance of the ManagedThread class, specifying a delegate that allows an object to be passed to the thread when the thread is started.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread__ctor_2">ManagedThread(ThreadStart)</a></td><td>
Initializes a new instance of the ManagedThread class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread__ctor">ManagedThread(ContextCallback, ExecutionContext)</a></td><td>
Initializes a new instance of the ManagedThread class, specifying a delegate that allows an object to be passed to the thread when the thread is started and allowing the user to specify an alternate execution context for the thread.</td></tr></table>&nbsp;
<a href="#managedthread-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_IsAlive">IsAlive</a></td><td>
Gets a value indicating the execution status of the current thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_Name">Name</a></td><td>
Gets or sets the name of the thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_Priority">Priority</a></td><td>
Gets or sets a value indicating the scheduling priority of a thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_RunTime">RunTime</a></td><td>
Gets the total amount of time, in seconds, that the managed thread has been active.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_StartTime">StartTime</a></td><td>
Get the time, in ticks, that the thread started executing</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_State">State</a></td><td>
An object containing data to be used by the thread's execution method.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_Status">Status</a></td><td>
Gets a value containing the curretn status of the current thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_StopTime">StopTime</a></td><td>
Get the time, in ticks, that the thread finished executing</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_Tag">Tag</a></td><td>
An object that allows additional user defined information to be tracked along with this thread.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_ManagedThread_Type">Type</a></td><td>
Returns the managed thread type (either StandardThread or QueuedThread)</td></tr></table>&nbsp;
<a href="#managedthread-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Abort">Abort()</a></td><td>
Raises a ThreadAbortException in the thread on which it is invoked, to begin the process of terminating the thread. Calling this method usually terminates the thread.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Abort_1">Abort(Object)</a></td><td>
Raises a ThreadAbortException in the thread on which it is invoked, to begin the process of terminating the thread. Calling this method usually terminates the thread.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Join">Join()</a></td><td>
Blocks the calling thread until a thread terminates or the specified time elapses, while continuing to perform standard COM and SendMessage pumping.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Join_1">Join(Int32)</a></td><td>
Blocks the calling thread until a thread terminates or the specified time elapses, while continuing to perform standard COM and SendMessage pumping.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Join_2">Join(TimeSpan)</a></td><td>
Blocks the calling thread until a thread terminates or the specified time elapses, while continuing to perform standard COM and SendMessage pumping.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Start">Start()</a></td><td>
Causes a thread to be scheduled for execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_ManagedThread_Start_1">Start(Object)</a></td><td>
Causes a thread to be scheduled for execution.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#managedthread-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#managedthread-class">Back to Top</a>

## Remarks
This class works like any normal thread but provides the benefit of automatic tracking through the ManagedThreads collection, total thread runtime and the ability to run the thread in an alternate execution context

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />