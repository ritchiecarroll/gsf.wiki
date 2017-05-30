# HtmlHelper.Partial Method 
 

Includes the template with the specified name.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public TemplateWriter Partial(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null
)
```

**VB**<br />
``` VB
Public Function Partial ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing
) As TemplateWriter
```

**C++**<br />
``` C++
public:
TemplateWriter^ Partial(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr
)
```

**F#**<br />
``` F#
member Partial : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 
(* Defaults:
        let _model = defaultArg model null
        let _modelType = defaultArg modelType null
*)
-> TemplateWriter 

```

**JavaScript**<br />
``` JavaScript
function Partial(name, model, modelType);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The name of the template type in cache.</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The model or NULL if there is no model for the template.</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br /></dd></dl>

#### Return Value
Type: TemplateWriter<br />The template writer helper.

## See Also


#### Reference
<a href="T_GSF_Web_Model_HtmlHelper">HtmlHelper Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />