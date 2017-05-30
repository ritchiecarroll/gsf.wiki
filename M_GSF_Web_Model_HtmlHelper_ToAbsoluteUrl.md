# HtmlHelper.ToAbsoluteUrl Method 
 

Converts relative URL to an absolute URL.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> ToAbsoluteUrl(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> url,
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> request = null
)
```

**VB**<br />
``` VB
Public Function ToAbsoluteUrl ( 
	url As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional request As <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ ToAbsoluteUrl(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ url, 
	<a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a>^ request = nullptr
)
```

**F#**<br />
``` F#
member ToAbsoluteUrl : 
        url : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?request : <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">HttpRequestMessage</a> 
(* Defaults:
        let _request = defaultArg request null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function ToAbsoluteUrl(url, request);
```


#### Parameters
&nbsp;<dl><dt>url</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Relative URL.</dd><dt>request (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/hh159020" target="_blank">System.Net.Http.HttpRequestMessage</a><br />Request message.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Absolute URL.

## Remarks
If HttpRequestMessage is not specified, function will attempt to find message in ViewBag.Request.

## See Also


#### Reference
<a href="T_GSF_Web_Model_HtmlHelper">HtmlHelper Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />