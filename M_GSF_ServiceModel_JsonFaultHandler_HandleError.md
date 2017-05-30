# JsonFaultHandler.HandleError Method 
 

Enables error-related processing and returns a value that indicates whether the dispatcher aborts the session and the instance context in certain cases.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> HandleError(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> error
)
```

**VB**<br />
``` VB
Public Function HandleError ( 
	error As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> HandleError(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ error
) sealed
```

**F#**<br />
``` F#
abstract HandleError : 
        error : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override HandleError : 
        error : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function HandleError(error);
```


#### Parameters
&nbsp;<dl><dt>error</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The exception thrown during processing.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if Windows Communication Foundation (WCF) should not abort the session (if there is one) and instance context if the instance context is not <a href="http://msdn2.microsoft.com/en-us/library/ms586708" target="_blank">Single</a>; otherwise, false. The default is false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/aa345185" target="_blank">IErrorHandler.HandleError(Exception)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_JsonFaultHandler">JsonFaultHandler Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />