# EmailNotifier Class
 

Represents a notifier that can send notifications in email messages.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Adapters_Adapter">GSF.Adapters.Adapter</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Historian_Notifiers_NotifierBase">GSF.Historian.Notifiers.NotifierBase</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Historian.Notifiers.EmailNotifier<br />
**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class EmailNotifier : <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>
```

**VB**<br />
``` VB
Public Class EmailNotifier
	Inherits <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>
```

**C++**<br />
``` C++
public ref class EmailNotifier : public <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>
```

**F#**<br />
``` F#
type EmailNotifier =  
    class
        inherit <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Notifiers.EmailNotifier = function();

Type.createClass(
	'GSF.Historian.Notifiers.EmailNotifier',
	<a href="T_GSF_Historian_Notifiers_NotifierBase">GSF.Historian.Notifiers.NotifierBase</a>);
```

The EmailNotifier type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier__ctor">EmailNotifier</a></td><td>
Initializes a new instance of the EmailNotifier class.</td></tr></table>&nbsp;
<a href="#emailnotifier-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_Adapter">Adapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_EmailNotifier_EmailRecipients">EmailRecipients</a></td><td>
Gets or sets the email addresses (comma or semicolon delimited) where the email messages are to be sent.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_EmailNotifier_EmailSender">EmailSender</a></td><td>
Gets or sets the email address to be used for sending the email messages.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_EmailNotifier_EmailServer">EmailServer</a></td><td>
Gets or sets the SMTP server to use for sending the email messages.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the <a href="T_GSF_Adapters_Adapter">Adapter</a> is currently enabled.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_Adapter">Adapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Name">Name</a></td><td>
Gets the unique identifier of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_NotifierBase_NotifyOptions">NotifyOptions</a></td><td>
Gets or set <a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a> that can be processed by the notifier.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_NotifierBase_NotifyTimeout">NotifyTimeout</a></td><td>
Gets or sets the number of seconds to wait for <a href="M_GSF_Historian_Notifiers_NotifierBase_Notify">Notify(String, String, String, NotificationTypes)</a> to complete.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_Adapter">Adapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which <a href="T_GSF_Adapters_Adapter">Adapter</a> settings are to be saved to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_Status">Status</a></td><td>
Gets the descriptive status of the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_Adapter">Adapter</a>'s <a href="P_GSF_Adapters_Adapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr></table>&nbsp;
<a href="#emailnotifier-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_Adapter_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_NotifierBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the notifier and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Adapters_Adapter">Adapter</a> is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_Adapter_Initialize">Initialize</a></td><td>
Initializes the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier_LoadSettings">LoadSettings</a></td><td>
Loads saved EmailNotifier settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_LoadSettings">NotifierBase.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Notifiers_NotifierBase_Notify">Notify</a></td><td>
Process a notification.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier_NotifyAlarm">NotifyAlarm</a></td><td>
Processes a <a href="T_GSF_Historian_Notifiers_NotificationTypes">Alarm</a> notification.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_NotifyAlarm">NotifierBase.NotifyAlarm(String, String, String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier_NotifyHeartbeat">NotifyHeartbeat</a></td><td>
Processes a <a href="T_GSF_Historian_Notifiers_NotificationTypes">Heartbeat</a> notification.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_NotifyHeartbeat">NotifierBase.NotifyHeartbeat(String, String, String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier_NotifyInformation">NotifyInformation</a></td><td>
Processes a <a href="T_GSF_Historian_Notifiers_NotificationTypes">Information</a> notification.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_NotifyInformation">NotifierBase.NotifyInformation(String, String, String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier_NotifyWarning">NotifyWarning</a></td><td>
Processes a <a href="T_GSF_Historian_Notifiers_NotificationTypes">Warning</a> notification.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_NotifyWarning">NotifierBase.NotifyWarning(String, String, String)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnExecutionException">OnExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_NotifierBase_OnNotificationSendComplete">OnNotificationSendComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendComplete">NotificationSendComplete</a> event.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_NotifierBase_OnNotificationSendException">OnNotificationSendException</a></td><td>
Raises the <a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendException">NotificationSendException</a> event.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_NotifierBase_OnNotificationSendStart">OnNotificationSendStart</a></td><td>
Raises the <a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendStart">NotificationSendStart</a> event.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Notifiers_NotifierBase_OnNotificationSendTimeout">OnNotificationSendTimeout</a></td><td>
Raises the <a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendTimeout">NotificationSendTimeout</a> event.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Notifiers_EmailNotifier_SaveSettings">SaveSettings</a></td><td>
Saves EmailNotifier settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_SaveSettings">NotifierBase.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#emailnotifier-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a></td><td>
Occurs when <a href="T_GSF_Adapters_Adapter">Adapter</a> is disposed.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> encounters an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> during execution.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendComplete">NotificationSendComplete</a></td><td>
Occurs when a notification has been sent.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendException">NotificationSendException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while sending a notification.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendStart">NotificationSendStart</a></td><td>
Occurs when a notification is being sent.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendTimeout">NotificationSendTimeout</a></td><td>
Occurs when a timeout is encountered while sending a notification.
 (Inherited from <a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the <a href="T_GSF_Adapters_Adapter">Adapter</a> wants to provide a status update.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr></table>&nbsp;
<a href="#emailnotifier-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#emailnotifier-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />