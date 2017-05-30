# RazorEngine(*TLanguage*).Compile Method 
 

Compiles the specified template and caches it.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Compile(
	ITemplateKey key,
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> modelType = null
)
```

**VB**<br />
``` VB
Public Sub Compile ( 
	key As ITemplateKey,
	Optional modelType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> = Nothing
)
```

**C++**<br />
``` C++
public:
virtual void Compile(
	ITemplateKey^ key, 
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ modelType = nullptr
) sealed
```

**F#**<br />
``` F#
abstract Compile : 
        key : ITemplateKey * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 
(* Defaults:
        let _modelType = defaultArg modelType null
*)
-> unit 
override Compile : 
        key : ITemplateKey * 
        ?modelType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> 
(* Defaults:
        let _modelType = defaultArg modelType null
*)
-> unit 
```

**JavaScript**<br />
``` JavaScript
function Compile(key, modelType);
```


#### Parameters
&nbsp;<dl><dt>key</dt><dd>Type: ITemplateKey<br />\[Missing <param name="key"/> documentation for "M:GSF.Web.Model.RazorEngine`1.Compile(RazorEngine.Templating.ITemplateKey,System.Type)"\]</dd><dt>modelType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />\[Missing <param name="modelType"/> documentation for "M:GSF.Web.Model.RazorEngine`1.Compile(RazorEngine.Templating.ITemplateKey,System.Type)"\]</dd></dl>

#### Implements
IRazorEngineService.Compile(ITemplateKey, Type)<br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage) Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />