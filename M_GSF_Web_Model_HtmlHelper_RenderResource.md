# HtmlHelper.RenderResource Method (String, Type, Object)
 

Renders a Razor view from an embedded resource.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public IEncodedString RenderResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourceName,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null
)
```

**VB**<br />
``` VB
Public Function RenderResource ( 
	resourceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing
) As IEncodedString
```

**C++**<br />
``` C++
public:
IEncodedString^ RenderResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourceName, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr
)
```

**F#**<br />
``` F#
member RenderResource : 
        resourceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
(* Defaults:
        let _modelType = defaultArg modelType null
        let _model = defaultArg model null
*)
-> IEncodedString 

```

**JavaScript**<br />
``` JavaScript
function RenderResource(resourceName, modelType, model);
```


#### Parameters
&nbsp;<dl><dt>resourceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Embedded resource name.</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Type of model.</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />Model instance.</dd></dl>

#### Return Value
Type: IEncodedString<br />Rendered resource as an encoded string.

## See Also


#### Reference
<a href="T_GSF_Web_Model_HtmlHelper">HtmlHelper Class</a><br /><a href="Overload_GSF_Web_Model_HtmlHelper_RenderResource">RenderResource Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />