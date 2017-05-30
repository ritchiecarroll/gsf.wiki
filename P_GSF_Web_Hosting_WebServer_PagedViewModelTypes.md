# WebServer.PagedViewModelTypes Property 
 

Defines associated page view model types and data hub types for Razor pages, if any.

**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>>> PagedViewModelTypes { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property PagedViewModelTypes As <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>))
	Get
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^>^>^ PagedViewModelTypes {
	<a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^>^>^ get ();
}
```

**F#**<br />
``` F#
member PagedViewModelTypes : <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a><<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>>> with get

```

**JavaScript**<br />
``` JavaScript
function get_PagedViewModelTypes();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd287191" target="_blank">ConcurrentDictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/dd268536" target="_blank">Tuple</a>(<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>, <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>))

## Remarks
This dictionary associates Razor views based on a paged view model with associated <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> values.

## See Also


#### Reference
<a href="T_GSF_Web_Hosting_WebServer">WebServer Class</a><br /><a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br />