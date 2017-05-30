# SharedTimer Class
 

Represents a timer class that will group registered timer event callbacks that operate on the same interval in order to optimize thread pool queuing.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Threading.SharedTimer<br />
**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class SharedTimer : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public NotInheritable Class SharedTimer
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class SharedTimer sealed : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SharedTimer =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.SharedTimer = function();

Type.createClass(
	'GSF.Threading.SharedTimer',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The SharedTimer type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SharedTimer_AutoReset">AutoReset</a></td><td>
Gets or sets flag that indicates whether the SharedTimer should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event only once `false` or repeatedly `true`.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SharedTimer_Enabled">Enabled</a></td><td>
Gets or sets flag that indicates whether the SharedTimer should raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Threading_SharedTimer_Interval">Interval</a></td><td>
Gets or sets the interval at which to raise the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event.</td></tr></table>&nbsp;
<a href="#sharedtimer-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SharedTimer_Close">Close</a></td><td>
Stops the timer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SharedTimer_Dispose">Dispose</a></td><td>
Stops the timer and prevents reuse of the class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SharedTimer_Start">Start</a></td><td>
Starts raising the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event by setting <a href="P_GSF_Threading_SharedTimer_Enabled">Enabled</a> to `true`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Threading_SharedTimer_Stop">Stop</a></td><td>
Stops raising the <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event by setting <a href="P_GSF_Threading_SharedTimer_Enabled">Enabled</a> to `false`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#sharedtimer-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a></td><td>
Occurs when the timer interval elapses.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Threading_SharedTimer_UnhandledExceptions">UnhandledExceptions</a></td><td>
Occurs when <a href="E_GSF_Threading_SharedTimer_Elapsed">Elapsed</a> event throws an exception.</td></tr></table>&nbsp;
<a href="#sharedtimer-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#sharedtimer-class">Back to Top</a>

## Remarks

Externally the SharedTimer operations similar to the <a href="http://msdn2.microsoft.com/en-us/library/0tcs6ww8" target="_blank">Timer</a>. Internally the timer pools callbacks with the same <a href="P_GSF_Threading_SharedTimer_Interval">Interval</a> into a single timer where each callback is executed on the same thread, per instance of the <a href="T_GSF_Threading_SharedTimerScheduler">SharedTimerScheduler</a>.

Any long running callbacks that have a risk of long delays should not use SharedTimer as this will effect the reliability of all of the other SharedTimer instances for a given <a href="T_GSF_Threading_SharedTimerScheduler">SharedTimerScheduler</a>.


## See Also


#### Reference
<a href="N_GSF_Threading">GSF.Threading Namespace</a><br />