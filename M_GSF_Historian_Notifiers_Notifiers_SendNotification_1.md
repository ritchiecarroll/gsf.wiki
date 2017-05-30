# Notifiers.SendNotification Method (String, String, String, NotificationTypes)
 

Sends a notification.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SendNotification(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> subject,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> message,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> details,
	<a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a> notificationType
)
```

**VB**<br />
``` VB
Public Sub SendNotification ( 
	subject As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	message As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	details As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	notificationType As <a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a>
)
```

**C++**<br />
``` C++
public:
void SendNotification(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ subject, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ message, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ details, 
	<a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a> notificationType
)
```

**F#**<br />
``` F#
member SendNotification : 
        subject : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        message : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        details : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        notificationType : <a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SendNotification(subject, message, details, notificationType);
```


#### Parameters
&nbsp;<dl><dt>subject</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Subject matter for the notification.</dd><dt>message</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Brief message for the notification.</dd><dt>details</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Detailed message for the notification.</dd><dt>notificationType</dt><dd>Type: <a href="T_GSF_Historian_Notifiers_NotificationTypes">GSF.Historian.Notifiers.NotificationTypes</a><br />One of the <a href="T_GSF_Historian_Notifiers_NotificationTypes">NotificationTypes</a> values.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_Notifiers">Notifiers Class</a><br /><a href="Overload_GSF_Historian_Notifiers_Notifiers_SendNotification">SendNotification Overload</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />