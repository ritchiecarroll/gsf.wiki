# RazorEngine(*TLanguage*).GetKey Method 
 

Gets a given key from the ITemplateManager implementation. See GetKey(String, ResolveType, ITemplateKey).

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ITemplateKey GetKey(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> name,
	ResolveType resolveType = ResolveType.Global,
	ITemplateKey context = null
)
```

**VB**<br />
``` VB
Public Function GetKey ( 
	name As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional resolveType As ResolveType = ResolveType.Global,
	Optional context As ITemplateKey = Nothing
) As ITemplateKey
```

**C++**<br />
``` C++
public:
virtual ITemplateKey^ GetKey(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ name, 
	ResolveType resolveType = ResolveType::Global, 
	ITemplateKey^ context = nullptr
) sealed
```

**F#**<br />
``` F#
abstract GetKey : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?resolveType : ResolveType * 
        ?context : ITemplateKey 
(* Defaults:
        let _resolveType = defaultArg resolveType ResolveType.Global
        let _context = defaultArg context null
*)
-> ITemplateKey 
override GetKey : 
        name : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?resolveType : ResolveType * 
        ?context : ITemplateKey 
(* Defaults:
        let _resolveType = defaultArg resolveType ResolveType.Global
        let _context = defaultArg context null
*)
-> ITemplateKey 
```

**JavaScript**<br />
``` JavaScript
function GetKey(name, resolveType, context);
```


#### Parameters
&nbsp;<dl><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />\[Missing <param name="name"/> documentation for "M:GSF.Web.Model.RazorEngine`1.GetKey(System.String,RazorEngine.Templating.ResolveType,RazorEngine.Templating.ITemplateKey)"\]</dd><dt>resolveType (Optional)</dt><dd>Type: ResolveType<br />\[Missing <param name="resolveType"/> documentation for "M:GSF.Web.Model.RazorEngine`1.GetKey(System.String,RazorEngine.Templating.ResolveType,RazorEngine.Templating.ITemplateKey)"\]</dd><dt>context (Optional)</dt><dd>Type: ITemplateKey<br />\[Missing <param name="context"/> documentation for "M:GSF.Web.Model.RazorEngine`1.GetKey(System.String,RazorEngine.Templating.ResolveType,RazorEngine.Templating.ITemplateKey)"\]</dd></dl>

#### Return Value
Type: ITemplateKey<br />\[Missing <returns> documentation for "M:GSF.Web.Model.RazorEngine`1.GetKey(System.String,RazorEngine.Templating.ResolveType,RazorEngine.Templating.ITemplateKey)"\]

#### Implements
IRazorEngineService.GetKey(String, ResolveType, ITemplateKey)<br />

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage) Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />