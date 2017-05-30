# ErrorLogger.OnLoggingException Method 
 

Raises the <a href="E_GSF_ErrorManagement_ErrorLogger_LoggingException">LoggingException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnLoggingException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnLoggingException ( 
	exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnLoggingException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception
)
```

**F#**<br />
``` F#
abstract OnLoggingException : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnLoggingException : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnLoggingException(exception);
```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to send to <a href="E_GSF_ErrorManagement_ErrorLogger_LoggingException">LoggingException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />