# ZeroMQClient.OnUnhandledUserException Method 
 

Raises the <a href="E_GSF_Communication_ClientBase_UnhandledUserException">UnhandledUserException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override void OnUnhandledUserException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Protected Overrides Sub OnUnhandledUserException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnUnhandledUserException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
) override
```

**F#**<br />
``` F#
abstract OnUnhandledUserException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnUnhandledUserException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnUnhandledUserException(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Exception to send to <a href="E_GSF_Communication_ClientBase_UnhandledUserException">UnhandledUserException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_ZeroMQClient">ZeroMQClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />