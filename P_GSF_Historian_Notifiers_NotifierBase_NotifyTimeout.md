# NotifierBase.NotifyTimeout Property 
 

Gets or sets the number of seconds to wait for <a href="M_GSF_Historian_Notifiers_NotifierBase_Notify">Notify(String, String, String, NotificationTypes)</a> to complete.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> NotifyTimeout { get; set; }
```

**VB**<br />
``` VB
Public Property NotifyTimeout As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> NotifyTimeout {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract NotifyTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
override NotifyTimeout : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_NotifyTimeout();
function set_NotifyTimeout(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Historian_Notifiers_INotifier_NotifyTimeout">INotifier.NotifyTimeout</a><br />

## Remarks
Set NotifyTimeout to -1 to wait indefinitely on <a href="M_GSF_Historian_Notifiers_NotifierBase_Notify">Notify(String, String, String, NotificationTypes)</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_NotifierBase">NotifierBase Class</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />