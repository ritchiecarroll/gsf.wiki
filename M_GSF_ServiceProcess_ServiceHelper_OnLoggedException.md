# ServiceHelper.OnLoggedException Method 
 

Raises <a href="E_GSF_ServiceProcess_ServiceHelper_LoggedException">LoggedException</a> event with logged exception.

**Namespace:**&nbsp;<a href="N_GSF_ServiceProcess">GSF.ServiceProcess</a><br />**Assembly:**&nbsp;GSF.ServiceProcess (in GSF.ServiceProcess.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnLoggedException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> ex
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnLoggedException ( 
	ex As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnLoggedException(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ ex
)
```

**F#**<br />
``` F#
abstract OnLoggedException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnLoggedException : 
        ex : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnLoggedException(ex);
```


#### Parameters
&nbsp;<dl><dt>ex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Logged <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_ServiceProcess_ServiceHelper">ServiceHelper Class</a><br /><a href="N_GSF_ServiceProcess">GSF.ServiceProcess Namespace</a><br />