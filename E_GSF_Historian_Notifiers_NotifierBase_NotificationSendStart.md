# NotifierBase.NotificationSendStart Event
 

Occurs when a notification is being sent.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a> NotificationSendStart
```

**VB**<br />
``` VB
Public Event NotificationSendStart As <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>
```

**C++**<br />
``` C++
public:
virtual  event <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ NotificationSendStart {
	void add (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
	void remove (<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>^ value);
}
```

**F#**<br />
``` F#
abstract NotificationSendStart : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>
override NotificationSendStart : IEvent<<a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">EventHandler</a>,
    <a href="http://msdn2.microsoft.com/en-us/library/118wxtk3" target="_blank">EventArgs</a>>
```

**JavaScript**<br />
``` JavaScript
function add_NotificationSendStart(value);
function remove_NotificationSendStart(value);
```


#### Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/xhb70ccc" target="_blank">System.EventHandler</a>

#### Implements
<a href="E_GSF_Historian_Notifiers_INotifier_NotificationSendStart">INotifier.NotificationSendStart</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase Class</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />