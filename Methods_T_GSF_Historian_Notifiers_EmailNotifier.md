# EmailNotifier Methods
 

The <a href="T_GSF_Historian_Notifiers_EmailNotifier">EmailNotifier</a> type exposes the following members.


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
Loads saved <a href="T_GSF_Historian_Notifiers_EmailNotifier">EmailNotifier</a> settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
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
Saves <a href="T_GSF_Historian_Notifiers_EmailNotifier">EmailNotifier</a> settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Historian_Notifiers_NotifierBase_SaveSettings">NotifierBase.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#emailnotifier-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#emailnotifier-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_EmailNotifier">EmailNotifier Class</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />