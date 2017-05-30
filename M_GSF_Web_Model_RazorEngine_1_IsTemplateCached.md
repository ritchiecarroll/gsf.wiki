# RazorEngine(*TLanguage*).IsTemplateCached Method 
 

Checks if a given template is already cached.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsTemplateCached(
	ITemplateKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType
)
```

**VB**<br />
``` VB
Public Function IsTemplateCached ( 
	key As ITemplateKey,
	modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsTemplateCached(
	ITemplateKey^ key, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType
) sealed
```

**F#**<br />
``` F#
abstract IsTemplateCached : 
        key : ITemplateKey * 
        modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override IsTemplateCached : 
        key : ITemplateKey * 
        modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function IsTemplateCached(key, modelType);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: ITemplateKey<br />\[Missing <param name="key"/> documentation for "M:GSF.Web.Model.RazorEngine`1.IsTemplateCached(RazorEngine.Templating.ITemplateKey,System.Type)"\]</dd><dt>modelType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="modelType"/> documentation for "M:GSF.Web.Model.RazorEngine`1.IsTemplateCached(RazorEngine.Templating.ITemplateKey,System.Type)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />\[Missing <returns> documentation for "M:GSF.Web.Model.RazorEngine`1.IsTemplateCached(RazorEngine.Templating.ITemplateKey,System.Type)"\]

#### Implements
IRazorEngineService.IsTemplateCached(ITemplateKey, Type)<br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage) Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />