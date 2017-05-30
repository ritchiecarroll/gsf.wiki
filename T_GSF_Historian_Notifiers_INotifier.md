# INotifier Interface
 

Defines a notifier that can process notification messages.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface INotifier : <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**VB**<br />
``` VB
Public Interface INotifier
	Inherits <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, 
	<a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**C++**<br />
``` C++
public interface class INotifier : <a href="T_GSF_Adapters_IAdapter">IAdapter</a>, 
	<a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>, <a href="T_GSF_IProvideStatus">IProvideStatus</a>, <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
```

**F#**<br />
``` F#
type INotifier =  
    interface
        interface <a href="T_GSF_Adapters_IAdapter">IAdapter</a>
        interface <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
        interface <a href="T_GSF_IProvideStatus">IProvideStatus</a>
        interface <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Notifiers.INotifier = function();
GSF.Historian.Notifiers.INotifier.createInterface('GSF.Historian.Notifiers.INotifier');
```

The INotifier type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_Domain">Domain</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> in which the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is executing.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the object is enabled.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_HostFile">HostFile</a></td><td>
Gets or sets the path to the file where the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> is housed.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_ISupportLifecycle_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_MemoryUsage">MemoryUsage</a></td><td>
Gets the memory utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> in bytes if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a>, otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Name">Name</a></td><td>
Gets the name of the object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_INotifier_NotifyOptions">NotifyOptions</a></td><td>
Gets or set <a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a> that can be processed by the notifier.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Notifiers_INotifier_NotifyTimeout">NotifyTimeout</a></td><td>
Gets or sets the number of seconds to wait for <a href="M_GSF_Historian_Notifiers_INotifier_Notify">Notify(String, String, String, NotificationTypes)</a> to complete.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_PersistSettings">PersistSettings</a></td><td>
Determines whether the object settings are to be persisted to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_ProcessorUsage">ProcessorUsage</a></td><td>
Gets the % processor utilization of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> if executing in a separate <a href="http://msdn2.microsoft.com/en-us/library/w124b5fa" target="_blank">AppDomain</a> otherwise <a href="http://msdn2.microsoft.com/en-us/library/c8481tka" target="_blank">NaN</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Configuration_IPersistSettings_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category name under which the object settings are persisted in the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IProvideStatus_Status">Status</a></td><td>
Gets the current status details about object providing status information.
 (Inherited from <a href="T_GSF_IProvideStatus">IProvideStatus</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a></td><td>
Gets or sets the text representation of the <a href="T_GSF_Adapters_IAdapter">IAdapter</a>'s <a href="P_GSF_Adapters_IAdapter_TypeName">TypeName</a>.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#inotifier-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_ISupportLifecycle_Initialize">Initialize</a></td><td>
Initializes the state of the object.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_LoadSettings">LoadSettings</a></td><td>
Loads saved settings from the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Notifiers_INotifier_Notify">Notify</a></td><td>
Process a notification.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Configuration_IPersistSettings_SaveSettings">SaveSettings</a></td><td>
Saves settings to the config file.
 (Inherited from <a href="T_GSF_Configuration_IPersistSettings">IPersistSettings</a>.)</td></tr></table>&nbsp;
<a href="#inotifier-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_ISupportLifecycle_Disposed">Disposed</a></td><td>
Raised after the source object has been properly disposed.
 (Inherited from <a href="T_GSF_ISupportLifecycle">ISupportLifecycle</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_IAdapter_ExecutionException">ExecutionException</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> encounters an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> during execution.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_INotifier_NotificationSendComplete">NotificationSendComplete</a></td><td>
Occurs when a notification has been sent.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_INotifier_NotificationSendException">NotificationSendException</a></td><td>
Occurs when an <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> is encountered while sending a notification.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_INotifier_NotificationSendStart">NotificationSendStart</a></td><td>
Occurs when a notification is being sent.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_Notifiers_INotifier_NotificationSendTimeout">NotificationSendTimeout</a></td><td>
Occurs when a timeout is encountered while sending a notification.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Adapters_IAdapter_StatusUpdate">StatusUpdate</a></td><td>
Occurs when the <a href="T_GSF_Adapters_IAdapter">IAdapter</a> wants to provide a status update.
 (Inherited from <a href="T_GSF_Adapters_IAdapter">IAdapter</a>.)</td></tr></table>&nbsp;
<a href="#inotifier-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br /><a href="T_GSF_Historian_Notifiers_NotificationTypes">GSF.Historian.Notifiers.NotificationTypes</a><br />