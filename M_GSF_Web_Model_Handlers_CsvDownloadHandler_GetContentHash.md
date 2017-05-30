# CsvDownloadHandler.GetContentHash Method 
 

Gets hash of response content based on any *request* parameters.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> GetContentHash(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> request
)
```

**VB**<br />
``` VB
Public Function GetContentHash ( 
	request As <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> GetContentHash(
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>^ request
) sealed
```

**F#**<br />
``` F#
abstract GetContentHash : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
override GetContentHash : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> -> <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> 
```

**JavaScript**<br />
``` JavaScript
function GetContentHash(request);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">System.Net.Http.HttpRequestMessage</a><br />HTTP request message.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Int64</a><br />\[Missing <returns> documentation for "M:GSF.Web.Model.Handlers.CsvDownloadHandler.GetContentHash(System.Net.Http.HttpRequestMessage)"\]

#### Implements
<a href="M_GSF_Web_Hosting_IHostedHttpHandler_GetContentHash">IHostedHttpHandler.GetContentHash(HttpRequestMessage)</a><br />

## Remarks
Value is only used when <a href="P_GSF_Web_Hosting_IHostedHttpHandler_UseClientCache">UseClientCache</a> is `true`.

## See Also


#### Reference
<a href="T_GSF_Web_Model_Handlers_CsvDownloadHandler">CsvDownloadHandler Class</a><br /><a href="N_GSF_Web_Model_Handlers">GSF.Web.Model.Handlers Namespace</a><br />