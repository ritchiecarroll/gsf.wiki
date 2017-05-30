# RunTimeLog Class
 

Represents a persisted run-time log that tracks last start, stop and running times.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.RunTimeLog<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class RunTimeLog : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, 
	<a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**VB**<br />
``` VB
Public Class RunTimeLog
	Implements <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**C++**<br />
``` C++
public ref class RunTimeLog : <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>
```

**F#**<br />
``` F#
type RunTimeLog =  
    class
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.RunTimeLog = function();

Type.createClass(
	'GSF.IO.RunTimeLog',
	null,
	<a href="T_GSF_ISupportLifecycle">GSF.ISupportLifecycle</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>,
	<a href="T_GSF_IProvideStatus">GSF.IProvideStatus</a>);
```

The RunTimeLog type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_RunTimeLog__ctor">RunTimeLog</a></td><td>
Creates a new run-time log.</td></tr></table>&nbsp;
<a href="#runtimelog-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the run-time log is enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_FileName">FileName</a></td><td>
Gets or sets the file name for the run-time log; file name can be set with a relative path.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_RunningTime">RunningTime</a></td><td>
Gets last known running-time (10-second resolution).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_StartTime">StartTime</a></td><td>
Gets last known start-time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_Status">Status</a></td><td>
Gets the current status details about RunTimeLog.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_StopTime">StopTime</a></td><td>
Gets last known stop-time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_RunTimeLog_UpTime">UpTime</a></td><td>
Gets the up-time calculation for run-time log, i.e., <a href="P_GSF_IO_RunTimeLog_RunningTime">RunningTime</a> - <a href="P_GSF_IO_RunTimeLog_StartTime">StartTime</a> (10-second resolution).</td></tr></table>&nbsp;
<a href="#runtimelog-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_RunTimeLog_Dispose">Dispose()</a></td><td>
Releases all the resources used by the RunTimeLog object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_RunTimeLog_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the RunTimeLog object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_RunTimeLog_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the RunTimeLog object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_RunTimeLog_Initialize">Initialize</a></td><td>
Initialize the run-time log.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_RunTimeLog_OnProcessException">OnProcessException</a></td><td>
Raises <a href="E_GSF_IO_RunTimeLog_ProcessException">ProcessException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_RunTimeLog_ReadLog">ReadLog</a></td><td>
Reads the run-time log.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_RunTimeLog_WriteLog">WriteLog</a></td><td>
Writes the run-time log - times are in a human readable format.</td></tr></table>&nbsp;
<a href="#runtimelog-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_RunTimeLog_Disposed">Disposed</a></td><td>
Raised after the run-time log has been properly disposed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_RunTimeLog_ProcessException">ProcessException</a></td><td>
Event is raised when there is an exception encountered while processing run-time log.</td></tr></table>&nbsp;
<a href="#runtimelog-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_RunTimeLog_DateTimeFormat">DateTimeFormat</a></td><td>
Date-time format used by RunTimeLog.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_RunTimeLog_LastRunningTimeKey">LastRunningTimeKey</a></td><td>
Log file key name for last running time used by RunTimeLog.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_RunTimeLog_LastStartTimeKey">LastStartTimeKey</a></td><td>
Log file key name for last start time used by RunTimeLog.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_RunTimeLog_LastStopTimeKey">LastStopTimeKey</a></td><td>
Log file key name for last stop time used by RunTimeLog.</td></tr></table>&nbsp;
<a href="#runtimelog-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#runtimelog-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />