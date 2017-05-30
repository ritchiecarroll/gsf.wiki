# IPolicyRetriever.GetSilverlightPolicy Method 
 

Gets policy stream for Silverlight applications.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/clientaccesspolicy.xml")]
<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> GetSilverlightPolicy()
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>
<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate := "/clientaccesspolicy.xml")>
Function GetSilverlightPolicy As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>]
[<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = L"/clientaccesspolicy.xml")]
<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ GetSilverlightPolicy()
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms576472" target="_blank">OperationContractAttribute</a>>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb536021" target="_blank">WebGetAttribute</a>(UriTemplate = "/clientaccesspolicy.xml")>]
abstract GetSilverlightPolicy : unit -> <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> 

```

**JavaScript**<br />
``` JavaScript
function GetSilverlightPolicy();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a><br />Stream containing clientaccesspolicy.xml.

## See Also


#### Reference
<a href="T_GSF_ServiceModel_IPolicyRetriever">IPolicyRetriever Interface</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />