# EventTimer Class
 

A reoccurring timer that fires on a given interval. This event timer will always fire at the top of the specified interval. If the callback takes too long, the next interval will be skipped.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Diagnostics_DisposableLoggingClassBase">GSF.Diagnostics.DisposableLoggingClassBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Threading.EventTimer<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class EventTimer : <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>
```

**VB**<br />
``` VB
Public Class EventTimer
	Inherits <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>
```

**C++**<br />
``` C++
public ref class EventTimer : public <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>
```

**F#**<br />
``` F#
type EventTimer =  
    class
        inherit <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.EventTimer = function();

Type.createClass(
	'GSF.Threading.EventTimer',
	<a href="T_GSF_Diagnostics_DisposableLoggingClassBase">GSF.Diagnostics.DisposableLoggingClassBase</a>);
```

The EventTimer type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Diagnostics_DisposableLoggingClassBase_Log">Log</a></td><td>
The <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> for logging messages.
 (Inherited from <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_EventTimer_TimeUntilNextExecution">TimeUntilNextExecution</a></td><td>
The amount of time before the next interval will occur.</td></tr></table>&nbsp;
<a href="#eventtimer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_EventTimer_ChangeTimer">ChangeTimer</a></td><td>
Modifies the timer. Note, it takes some time for this timer to go into effect.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Diagnostics_DisposableLoggingClassBase_CheckDisposed">CheckDisposed</a></td><td>
Checks if the class has been disposed, throws an exception if this is the case.
 (Inherited from <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_EventTimer_Create">Create</a></td><td>
Creates a EventTimer on the specified interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_EventTimer_CreateHours">CreateHours</a></td><td>
Creates a EventTimer on the specified interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_EventTimer_CreateMinutes">CreateMinutes</a></td><td>
Creates a EventTimer on the specified interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Threading_EventTimer_CreateSeconds">CreateSeconds</a></td><td>
Creates a EventTimer on the specified interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_DisposableLoggingClassBase_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a> object.
 (Inherited from <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Threading_EventTimer_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a> object and optionally releases the managed resources.
 (Overrides <a href="M_GSF_Diagnostics_DisposableLoggingClassBase_Dispose_1">DisposableLoggingClassBase.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Diagnostics_DisposableLoggingClassBase_Finalize">Finalize</a></td><td>
This code is here to detect when finalizers are called rather than a class be properly disposed.
 (Inherited from <a href="T_GSF_Diagnostics_DisposableLoggingClassBase">DisposableLoggingClassBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_EventTimer_RunNow">RunNow</a></td><td>
Immediately executes the timer, not waiting for the elapsed interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_EventTimer_Start">Start</a></td><td>
Starts the watching</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#eventtimer-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Threading_EventTimer_Elapsed">Elapsed</a></td><td>
An event that fires every time the specified period elapses.</td></tr></table>&nbsp;
<a href="#eventtimer-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#eventtimer-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />