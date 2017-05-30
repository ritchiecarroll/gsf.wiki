# HtmlHelper.RenderResource(*T*) Method (String, *T*)
 

Renders a Razor view from an embedded resource.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public IEncodedString RenderResource<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> resourceName,
	T model
)

```

**VB**<br />
``` VB
Public Function RenderResource(Of T) ( 
	resourceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	model As T
) As IEncodedString
```

**C++**<br />
``` C++
public:
generic<typename T>
IEncodedString^ RenderResource(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ resourceName, 
	T model
)
```

**F#**<br />
``` F#
member RenderResource : 
        resourceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        model : 'T -> IEncodedString 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>resourceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Embedded resource name.</dd><dt>model</dt><dd>Type: *T*<br />Model instance.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Type of model.</dd></dl>

#### Return Value
Type: IEncodedString<br />Rendered resource as an encoded string.

## See Also


#### Reference
<a href="T_GSF_Web_Model_HtmlHelper">HtmlHelper Class</a><br /><a href="Overload_GSF_Web_Model_HtmlHelper_RenderResource">RenderResource Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />