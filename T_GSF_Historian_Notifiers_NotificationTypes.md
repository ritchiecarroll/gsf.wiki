# NotificationTypes Enumeration
 

Indicates the type of notification being sent using a <a href="T_GSF_Historian_Notifiers_INotifier">Notifier</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum NotificationTypes
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration NotificationTypes
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class NotificationTypes
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type NotificationTypes
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Notifiers.NotificationTypes = function();
GSF.Historian.Notifiers.NotificationTypes.createEnum('GSF.Historian.Notifiers.NotificationTypes', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Historian.Notifiers.NotificationTypes.Unknown">**Unknown**</td><td>0</td><td>Notification is of unknown type.</td></tr><tr><td /><td target="F:GSF.Historian.Notifiers.NotificationTypes.Information">**Information**</td><td>1</td><td>Notification is informational in nature.</td></tr><tr><td /><td target="F:GSF.Historian.Notifiers.NotificationTypes.Warning">**Warning**</td><td>2</td><td>Notification is being sent to report a warning.</td></tr><tr><td /><td target="F:GSF.Historian.Notifiers.NotificationTypes.Alarm">**Alarm**</td><td>4</td><td>Notification is being sent to report an alarm.</td></tr><tr><td /><td target="F:GSF.Historian.Notifiers.NotificationTypes.Heartbeat">**Heartbeat**</td><td>8</td><td>Notification is being sent to report activity.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />