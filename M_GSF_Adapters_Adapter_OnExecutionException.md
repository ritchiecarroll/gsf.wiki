# Adapter.OnExecutionException Method 
 

Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.

**Namespace:**&nbsp;<a href="N_GSF_Adapters">GSF.Adapters</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual void OnExecutionException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> activityDescription,
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> encounteredException
)
```

**VB**<br />
``` VB
Protected Overridable Sub OnExecutionException ( 
	activityDescription As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	encounteredException As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
)
```

**C++**<br />
``` C++
protected:
virtual void OnExecutionException(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ activityDescription, 
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ encounteredException
)
```

**F#**<br />
``` F#
abstract OnExecutionException : 
        activityDescription : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        encounteredException : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
override OnExecutionException : 
        activityDescription : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        encounteredException : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function OnExecutionException(activityDescription, encounteredException);
```


#### Parameters
&nbsp;<dl><dt>activityDescription</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Activity description to send to <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.</dd><dt>encounteredException</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />Encountered <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> to send to <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Adapters_Adapter">Adapter Class</a><br /><a href="N_GSF_Adapters">GSF.Adapters Namespace</a><br />