# ErrorLogger.Log Method (Exception, Boolean)
 

Logs information about the encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Log(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> exception,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> exitApplication
)
```

**VB**<br />
``` VB
Public Sub Log ( 
	exception As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>,
	exitApplication As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
public:
void Log(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ exception, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> exitApplication
)
```

**F#**<br />
``` F#
member Log : 
        exception : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> * 
        exitApplication : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function Log(exception, exitApplication);
```


#### Parameters
&nbsp;<dl><dt>exception</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> whose information is to be logged.</dd><dt>exitApplication</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />true to exit the application; otherwise false.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger Class</a><br /><a href="Overload_GSF_ErrorManagement_ErrorLogger_Log">Log Overload</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />