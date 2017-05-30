# NotifierBase.OnNotificationSendException Method 
 

Raises the <a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendException">NotificationSendException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnNotificationSendException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnNotificationSendException ( 
	exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnNotificationSendException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception
)
```

**F#**<br />
``` F#
abstract OnNotificationSendException : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnNotificationSendException : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnNotificationSendException(exception);
```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to send to <a href="E_GSF_Historian_Notifiers_NotifierBase_NotificationSendException">NotificationSendException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase Class</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />