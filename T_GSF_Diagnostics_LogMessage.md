# LogMessage Class
 

An individual log message.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Diagnostics.LogMessage<br />
**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class LogMessage
```

**VB**<br />
``` VB
Public NotInheritable Class LogMessage
```

**C++**<br />
``` C++
public ref class LogMessage sealed
```

**F#**<br />
``` F#
[<SealedAttribute>]
type LogMessage =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogMessage = function();

Type.createClass(
	'GSF.Diagnostics.LogMessage');
```

The LogMessage type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_AssemblyName">AssemblyName</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/xbe1wdx9" target="_blank">Assembly</a> associated with <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> that generated the message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_Classification">Classification</a></td><td>
The classification of the message</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_EventName">EventName</a></td><td>
The event name of this log message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_Flags">Flags</a></td><td>
The flags associated with the message</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_Level">Level</a></td><td>
The level associated with the message</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_MessageSuppression">MessageSuppression</a></td><td>
The suppression level assigned to this log message</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_RelatedTypes">RelatedTypes</a></td><td>
All related types such as interfaces/parent classes for the current type.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Diagnostics_LogMessage_TypeName">TypeName</a></td><td>
The <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> associated with <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> that generated the message.</td></tr></table>&nbsp;
<a href="#logmessage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogMessage_GetMessage">GetMessage</a></td><td>
Gets the details of the message.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Diagnostics_LogMessage_ToString">ToString</a></td><td>
Returns a string that represents the current object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#logmessage-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_CurrentStackMessages">CurrentStackMessages</a></td><td>
The message stack that existed when this LogMessage was published.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_CurrentStackTrace">CurrentStackTrace</a></td><td>
The stack trace that existed when this LogMessage was published.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_Details">Details</a></td><td>
A long text field with the details of the message. Can be String.Empty.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_EventPublisherDetails">EventPublisherDetails</a></td><td>
Contains details about the <a href="T_GSF_Diagnostics_LogEventPublisher">LogEventPublisher</a> that published this LogMessage.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a></td><td>
An exception object if one is provided. Can be null. Since the exception is not serialized to the disk, it will be null when loaded.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_ExceptionString">ExceptionString</a></td><td>
A string representation of the exception. Can be String.Empty. If loaded from the disk, since exception objects cannot be serialized, the <a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a> will be null and this field will have the string representation of <a href="F_GSF_Diagnostics_LogMessage_Exception">Exception</a></td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_InitialStackMessages">InitialStackMessages</a></td><td>
The message stack that existed when the <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> was originally constructed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_InitialStackTrace">InitialStackTrace</a></td><td>
The stack trace that existed when the <a href="T_GSF_Diagnostics_LogPublisher">LogPublisher</a> was originally constructed.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_ManagedThreadID">ManagedThreadID</a></td><td>
The Managed Thread ID of the thread that created this message. This is primarily to assist in future log viewing applications where it is beneficial to track the thread.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_Message">Message</a></td><td>
A specific message about the event giving more specifics about the actual message. Typically, this will be up to 1 line of text. Can be String.Empty.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_PreviousFirstChanceExceptionSequenceNumber">PreviousFirstChanceExceptionSequenceNumber</a></td><td>
A sequence number maintained by each thread thread of the previous first chance exception that was thrown. This is used to assist LogFileViewer associate log messages with properly handled first chance exceptions.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")</td><td><a href="F_GSF_Diagnostics_LogMessage_UtcTime">UtcTime</a></td><td>
The time that the message was created.</td></tr></table>&nbsp;
<a href="#logmessage-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#logmessage-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />