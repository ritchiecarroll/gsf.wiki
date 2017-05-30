# IPolicyRetriever.GetFlashPolicy Method 
 

Gets policy stream for Flash applications.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/crossdomain.xml")]
<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> GetFlashPolicy()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate := "/crossdomain.xml")>
Function GetFlashPolicy As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = L"/crossdomain.xml")]
<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ GetFlashPolicy()
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/crossdomain.xml")>]
abstract GetFlashPolicy : unit -> <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> 

```

**JavaScript**<br />
``` JavaScript
function GetFlashPolicy();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />Stream containing crossdomain.xml.

## See Also


#### Reference
<a href="T_GSF_ServiceModel_IPolicyRetriever">IPolicyRetriever Interface</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />