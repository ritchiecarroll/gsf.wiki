# LogSubscriber Class
 

Subscribes to log events.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.LogSubscriber<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class LogSubscriber : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public NotInheritable Class LogSubscriber
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class LogSubscriber sealed : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type LogSubscriber =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogSubscriber = function();

Type.createClass(
	'GSF.Diagnostics.LogSubscriber',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The LogSubscriber type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_Clear">Clear</a></td><td>
Clears all subscriptions</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_Dispose">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_IgnoreAll">IgnoreAll</a></td><td>
Ignore all messages of this verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_IgnoreAssembly">IgnoreAssembly(Assembly, VerboseLevel)</a></td><td>
Ignore all messages of this verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_IgnoreAssembly_1">IgnoreAssembly(String, VerboseLevel)</a></td><td>
Ignore all messages of this verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_IgnoreType">IgnoreType(String, VerboseLevel)</a></td><td>
Ignore all messages of this verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_IgnoreType_1">IgnoreType(Type, VerboseLevel)</a></td><td>
Ignore all messages of this verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_SubscribeToAll">SubscribeToAll</a></td><td>
Subscribes to all publishers with the specified verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_SubscribeToAssembly">SubscribeToAssembly(Assembly, VerboseLevel)</a></td><td>
Subscribes to the publisher of the specified assembly with the specified verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_SubscribeToAssembly_1">SubscribeToAssembly(String, VerboseLevel)</a></td><td>
Subscribes to the publisher of the specified assembly with the specified verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_SubscribeToType">SubscribeToType(String, VerboseLevel)</a></td><td>
Subscribes to the publisher of the specified type expression with the specified verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogSubscriber_SubscribeToType_1">SubscribeToType(Type, VerboseLevel)</a></td><td>
Subscribes to the publisher of the specified type with the specified verbose level.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#logsubscriber-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Diagnostics_LogSubscriber_NewLogMessage">NewLogMessage</a></td><td>
Event handler for the logs that are raised.</td></tr></table>&nbsp;
<a href="#logsubscriber-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#logsubscriber-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />