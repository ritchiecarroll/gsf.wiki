# ServiceProcess Class
 

Represents a process that executes asynchronously inside a <a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.ServiceProcess.ServiceProcess<br />
**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ServiceProcess : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Class ServiceProcess
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public ref class ServiceProcess : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type ServiceProcess =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.ServiceProcess.ServiceProcess = function();

Type.createClass(
	'GSF.ServiceProcess.ServiceProcess',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>);
```

The ServiceProcess type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess__ctor">ServiceProcess</a></td><td>
Initializes a new instance of the ServiceProcess class.</td></tr></table>&nbsp;
<a href="#serviceprocess-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_Arguments">Arguments</a></td><td>
Gets or sets the arguments to be passed in to the <a href="P_GSF_ServiceProcess_ServiceProcess_ExecutionMethod">ExecutionMethod</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_ServiceProcess_ServiceProcessState">ServiceProcessState</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_ExecutionMethod">ExecutionMethod</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that gets invoked when <a href="M_GSF_ServiceProcess_ServiceProcess_Start">Start()</a> is called.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_ExecutionStartTime">ExecutionStartTime</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> when execution of ServiceProcess last started.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_ExecutionStopTime">ExecutionStopTime</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> when execution of ServiceProcess last completed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_LastExecutionTime">LastExecutionTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> taken by the ServiceProcess during the last execution.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_Name">Name</a></td><td>
Gets or sets the name of the ServiceProcess.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ServiceProcess_ServiceProcess_Status">Status</a></td><td>
Gets the descriptive status of the ServiceProcess.</td></tr></table>&nbsp;
<a href="#serviceprocess-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_Abort">Abort</a></td><td>
Stops the execution of ServiceProcess if it executing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_Dispose">Dispose()</a></td><td>
Releases all the resources used by the ServiceProcess object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the ServiceProcess and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the ServiceProcess object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_OnStateChanged">OnStateChanged</a></td><td>
Raises the <a href="E_GSF_ServiceProcess_ServiceProcess_StateChanged">StateChanged</a> event.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_Start">Start()</a></td><td>
Starts the execution of ServiceProcess.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ServiceProcess_ServiceProcess_Start_1">Start(Object[])</a></td><td>
Starts the execution of ServiceProcess.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#serviceprocess-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ServiceProcess_ServiceProcess_StateChanged">StateChanged</a></td><td>
Occurs when the <a href="P_GSF_ServiceProcess_ServiceProcess_CurrentState">CurrentState</a> of the ServiceProcess changes.</td></tr></table>&nbsp;
<a href="#serviceprocess-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#serviceprocess-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br /><a href="T_GSF_ServiceProcess_ServiceHelper">GSF.ServiceProcess.ServiceHelper</a><br />