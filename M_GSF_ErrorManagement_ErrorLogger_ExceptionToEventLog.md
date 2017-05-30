# ErrorLogger.ExceptionToEventLog Method 
 

Logs encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to the <a href="http://msdn2.microsoft.com/en-us/library/34xfdz6a" target="_blank">EventLog</a>.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void ExceptionToEventLog(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception
)
```

**VB**<br />
``` VB
Protected Overridable Sub ExceptionToEventLog ( 
	exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void ExceptionToEventLog(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception
)
```

**F#**<br />
``` F#
abstract ExceptionToEventLog : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override ExceptionToEventLog : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function ExceptionToEventLog(exception);
```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br /><a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> that was encountered.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />