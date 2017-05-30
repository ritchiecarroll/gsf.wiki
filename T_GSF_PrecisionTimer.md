# PrecisionTimer Class
 

Represents a high-resolution timer and timestamp class.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PrecisionTimer<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class PrecisionTimer : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class PrecisionTimer
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class PrecisionTimer : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type PrecisionTimer =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PrecisionTimer = function();

Type.createClass(
	'GSF.PrecisionTimer',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The PrecisionTimer type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PrecisionTimer__ctor">PrecisionTimer</a></td><td>
Initializes a new instance of the PrecisionTimer class.</td></tr></table>&nbsp;
<a href="#precisiontimer-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PrecisionTimer_AutoReset">AutoReset</a></td><td>
Gets or sets a value indicating whether the PrecisionTimer should raise the <a href="E_GSF_PrecisionTimer_Tick">Tick</a> event each time the specified period elapses or only after the first time it elapses.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")![Static member](media/static.gif "Static member")</td><td><a href="P_GSF_PrecisionTimer_Capabilities">Capabilities</a></td><td>
Gets the system multimedia timer capabilities.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PrecisionTimer_EventArgs">EventArgs</a></td><td>
Gets <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a> specified in <a href="M_GSF_PrecisionTimer_Start_1">Start(EventArgs)</a> used to pass into <a href="E_GSF_PrecisionTimer_Tick">Tick</a> event.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PrecisionTimer_IsRunning">IsRunning</a></td><td>
Gets a value indicating whether the PrecisionTimer is running.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PrecisionTimer_Period">Period</a></td><td>
Gets or sets the time between <a href="E_GSF_PrecisionTimer_Tick">Tick</a> events, in milliseconds.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PrecisionTimer_Resolution">Resolution</a></td><td>
Gets or sets the PrecisionTimer resolution, in milliseconds.</td></tr></table>&nbsp;
<a href="#precisiontimer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PrecisionTimer_ClearMinimumTimerResolution">ClearMinimumTimerResolution</a></td><td>
Clears a previously set minimum timer resolution established using <a href="M_GSF_PrecisionTimer_SetMinimumTimerResolution">SetMinimumTimerResolution(Int32)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PrecisionTimer_Dispose">Dispose()</a></td><td>
Releases all the resources used by the PrecisionTimer object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PrecisionTimer_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the PrecisionTimer object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PrecisionTimer_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the PrecisionTimer object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PrecisionTimer_SetMinimumTimerResolution">SetMinimumTimerResolution</a></td><td>
Requests a minimum resolution for periodic timers such as the PrecisionTimer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PrecisionTimer_Start">Start()</a></td><td>
Starts the PrecisionTimer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PrecisionTimer_Start_1">Start(EventArgs)</a></td><td>
Starts the PrecisionTimer with the specified <a href="P_GSF_PrecisionTimer_EventArgs">EventArgs</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PrecisionTimer_Stop">Stop</a></td><td>
Stops PrecisionTimer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#precisiontimer-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PrecisionTimer_Started">Started</a></td><td>
Occurs when the PrecisionTimer has started.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PrecisionTimer_Stopped">Stopped</a></td><td>
Occurs when the PrecisionTimer has stopped.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PrecisionTimer_Tick">Tick</a></td><td>
Occurs when the PrecisionTimer period has elapsed.</td></tr></table>&nbsp;
<a href="#precisiontimer-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#precisiontimer-class">Back to Top</a>

## Remarks
For Windows deployments, implementation is based on the Windows multimedia timer. For other deployments, e.g., POSIX, implementation uses a basic timer for compatibility - this should have ~10ms of resolution when used on standard Linux systems.

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />