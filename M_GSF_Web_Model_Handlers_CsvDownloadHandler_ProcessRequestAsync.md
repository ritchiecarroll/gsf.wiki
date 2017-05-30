# CsvDownloadHandler.ProcessRequestAsync Method 
 

Enables processing of HTTP web requests by a custom handler that implements the <a href="T_GSF_Web_Hosting_IHostedHttpHandler">IHostedHttpHandler</a> interface.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> ProcessRequestAsync(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> request,
	<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a> response,
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken
)
```

**VB**<br />
``` VB
Public Function ProcessRequestAsync ( 
	request As <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>,
	response As <a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>,
	cancellationToken As <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a>^ ProcessRequestAsync(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>^ request, 
	<a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a>^ response, 
	<a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> cancellationToken
) sealed
```

**F#**<br />
``` F#
abstract ProcessRequestAsync : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> * 
        response : <a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a> * 
        cancellationToken : <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> 
override ProcessRequestAsync : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> * 
        response : <a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">HttpResponseMessage</a> * 
        cancellationToken : <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">CancellationToken</a> -> <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a> 
```

**JavaScript**<br />
``` JavaScript
function ProcessRequestAsync(request, response, cancellationToken);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">System.Net.Http.HttpRequestMessage</a><br />HTTP request message.</dd><dt>response</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159046" target="_blank">System.Net.Http.HttpResponseMessage</a><br />HTTP response message.</dd><dt>cancellationToken</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/dd384802" target="_blank">System.Threading.CancellationToken</a><br />Propagates notification from client that operations should be canceled.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd235678" target="_blank">Task</a><br />\[Missing <returns> documentation for "M:GSF.Web.Model.Handlers.CsvDownloadHandler.ProcessRequestAsync(System.Net.Http.HttpRequestMessage,System.Net.Http.HttpResponseMessage,System.Threading.CancellationToken)"\]

#### Implements
<a href="M_GSF_Web_Hosting_IHostedHttpHandler_ProcessRequestAsync">IHostedHttpHandler.ProcessRequestAsync(HttpRequestMessage, HttpResponseMessage, CancellationToken)</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_Handlers_CsvDownloadHandler">CsvDownloadHandler Class</a><br /><a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers Namespace</a><br />