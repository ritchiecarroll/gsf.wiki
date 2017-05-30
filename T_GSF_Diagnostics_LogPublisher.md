# LogPublisher Class
 

A publisher of log messages.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.LogPublisher<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class LogPublisher
```

**VB**<br />
``` VB
Public Class LogPublisher
```

**C++**<br />
``` C++
public ref class LogPublisher
```

**F#**<br />
``` F#
type LogPublisher =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogPublisher = function();

Type.createClass(
	'GSF.Diagnostics.LogPublisher');
```

The LogPublisher type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogPublisher_MaxDistinctEventPublisherCount">MaxDistinctEventPublisherCount</a></td><td>
The maximum number of distinct events that this publisher can generate. (Default: 20)</td></tr></table>&nbsp;
<a href="#logpublisher-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_Publish_1">Publish(MessageLevel, String, String, String, Exception)</a></td><td>
Raises a log message with the provided data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_Publish">Publish(MessageLevel, MessageFlags, String, String, String, Exception)</a></td><td>
Raises a log message with the provided data.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_RegisterEvent_2">RegisterEvent(MessageLevel, String)</a></td><td>
Initializes an <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> with the provided values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_RegisterEvent">RegisterEvent(MessageLevel, MessageFlags, String)</a></td><td>
Initializes an <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> with the provided values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_RegisterEvent_3">RegisterEvent(MessageLevel, String, Int32, MessageRate, Int32)</a></td><td>
Initializes an <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> with the provided values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_RegisterEvent_1">RegisterEvent(MessageLevel, MessageFlags, String, Int32, MessageRate, Int32)</a></td><td>
Initializes an <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> with the provided values.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogPublisher_ToString">ToString</a></td><td>
Gets the full name of the type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#logpublisher-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogPublisher_InitialStackMessages">InitialStackMessages</a></td><td>
The stack messages that existed when this publisher was created. This can be modified by the user of this publisher. Any messages that get published by this class will automatically have this data added to the log message.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogPublisher_InitialStackTrace">InitialStackTrace</a></td><td>
The stack trace that existed when this publisher was created. This can be modified by the user of this publisher. Any messages that get published by this class will automatically have this data added to the log message.</td></tr></table>&nbsp;
<a href="#logpublisher-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#logpublisher-class">Back to Top</a>

## Remarks
<a href="F_GSF_Diagnostics_LogPublisher_InitialStackMessages">InitialStackMessages</a> and <a href="F_GSF_Diagnostics_LogPublisher_InitialStackTrace">InitialStackTrace</a> can be modified so messages that are generated with this instance will have this data appended to the log message. The user can either call one of the Publish overloads to lazily publish a message, or they can register a message with RegisterEvent so calling this message will incur little overhead. If registering an event, the user can check <a href="P_GSF_Diagnostics_LogEventPublisher_HasSubscribers">HasSubscribers</a> to determine if the log message can be skipped altogether. Registering events also allows the user to specify the auto-suppression algorithm and the depth of the stack trace that will be recorded on a message being raised.

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />