# RazorEngine(*TLanguage*).RunCompile Method 
 

Runs the given cached template. When the cache does not contain the template it will be compiled and cached beforehand.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void RunCompile(
	ITemplateKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a> writer,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> model = null,
	DynamicViewBag viewBag = null
)
```

**VB**<br />
``` VB
Public Sub RunCompile ( 
	key As ITemplateKey,
	writer As <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing,
	Optional model As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> = Nothing,
	Optional viewBag As DynamicViewBag = Nothing
)
```

**C++**<br />
``` C++
public:
virtual void RunCompile(
	ITemplateKey^ key, 
	<a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a>^ writer, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ model = nullptr, 
	DynamicViewBag^ viewBag = nullptr
) sealed
```

**F#**<br />
``` F#
abstract RunCompile : 
        key : ITemplateKey * 
        writer : <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?viewBag : DynamicViewBag 
(* Defaults:
        let _modelType = defaultArg modelType null
        let _model = defaultArg model null
        let _viewBag = defaultArg viewBag null
*)
-> unit 
override RunCompile : 
        key : ITemplateKey * 
        writer : <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">TextWriter</a> * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        ?model : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?viewBag : DynamicViewBag 
(* Defaults:
        let _modelType = defaultArg modelType null
        let _model = defaultArg model null
        let _viewBag = defaultArg viewBag null
*)
-> unit 
```

**JavaScript**<br />
``` JavaScript
function RunCompile(key, writer, modelType, model, viewBag);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: ITemplateKey<br />\[Missing <param name="key"/> documentation for "M:GSF.Web.Model.RazorEngine`1.RunCompile(RazorEngine.Templating.ITemplateKey,System.IO.TextWriter,System.Type,System.Object,RazorEngine.Templating.DynamicViewBag)"\]</dd><dt>writer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ywxh2328" target="_blank">System.IO.TextWriter</a><br />\[Missing <param name="writer"/> documentation for "M:GSF.Web.Model.RazorEngine`1.RunCompile(RazorEngine.Templating.ITemplateKey,System.IO.TextWriter,System.Type,System.Object,RazorEngine.Templating.DynamicViewBag)"\]</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="modelType"/> documentation for "M:GSF.Web.Model.RazorEngine`1.RunCompile(RazorEngine.Templating.ITemplateKey,System.IO.TextWriter,System.Type,System.Object,RazorEngine.Templating.DynamicViewBag)"\]</dd><dt>model (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />\[Missing <param name="model"/> documentation for "M:GSF.Web.Model.RazorEngine`1.RunCompile(RazorEngine.Templating.ITemplateKey,System.IO.TextWriter,System.Type,System.Object,RazorEngine.Templating.DynamicViewBag)"\]</dd><dt>viewBag (Optional)</dt><dd>Type: DynamicViewBag<br />\[Missing <param name="viewBag"/> documentation for "M:GSF.Web.Model.RazorEngine`1.RunCompile(RazorEngine.Templating.ITemplateKey,System.IO.TextWriter,System.Type,System.Object,RazorEngine.Templating.DynamicViewBag)"\]</dd></dl>

#### Implements
IRazorEngineService.RunCompile(ITemplateKey, TextWriter, Type, Object, DynamicViewBag)<br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage) Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />