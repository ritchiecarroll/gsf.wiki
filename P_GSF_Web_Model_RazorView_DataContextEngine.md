# RazorView.DataContextEngine Property 
 

Gets or sets <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> to use for the <a href="T_GSF_Web_Model_DataContext">DataContext</a> provided to the view; defaults to `null`.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> DataContextEngine { get; set; }
```

**VB**<br />
``` VB
Public Property DataContextEngine As <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ DataContextEngine {
	<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ get ();
	void set (<a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>^ value);
}
```

**F#**<br />
``` F#
member DataContextEngine : <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_DataContextEngine();
function set_DataContextEngine(value);
```


#### Property Value
Type: <a href="T_GSF_Web_Model_IRazorEngine">IRazorEngine</a>

## Remarks
This should typically not be changed. When value is `null`, the data context will use the default <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage)</a> instance for <a href="T_GSF_Web_Model_CSharpEmbeddedResource">CSharpEmbeddedResource</a> which is used to generate template based HTML input fields for a view. The default HTML input templates are defined as embedded resources in GSF.Web.

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorView">RazorView Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />