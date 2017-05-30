# Notifiers.ExecuteAdapterOperation Method 
 

Executes <a href="M_GSF_Historian_Notifiers_INotifier_Notify">Notify(String, String, String, NotificationTypes)</a> on the specified notifier *adapter*.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void ExecuteAdapterOperation(
	<a href="T_GSF_Historian_Notifiers_INotifier">INotifier</a> adapter,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> data
)
```

**VB**<br />
``` VB
Protected Overrides Sub ExecuteAdapterOperation ( 
	adapter As <a href="T_GSF_Historian_Notifiers_INotifier">INotifier</a>,
	data As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ExecuteAdapterOperation(
	<a href="T_GSF_Historian_Notifiers_INotifier">INotifier</a>^ adapter, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ data
) override
```

**F#**<br />
``` F#
abstract ExecuteAdapterOperation : 
        adapter : <a href="T_GSF_Historian_Notifiers_INotifier">INotifier</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override ExecuteAdapterOperation : 
        adapter : <a href="T_GSF_Historian_Notifiers_INotifier">INotifier</a> * 
        data : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ExecuteAdapterOperation(adapter, data);
```


#### Parameters
&nbsp;<dl><dt>adapter</dt><dd>Type: <a href="T_GSF_Historian_Notifiers_INotifier">GSF.Historian.Notifiers.INotifier</a><br />An <a href="T_GSF_Historian_Notifiers_INotifier">INotifier</a> object.</dd><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Data about the notification.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Historian_Notifiers_Notifiers">Notifiers Class</a><br /><a href="N_GSF_Historian_Notifiers">GSF.Historian.Notifiers Namespace</a><br />