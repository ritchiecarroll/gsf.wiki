# RazorEngine(*TLanguage*).GetConfiguredEngine Method 
 

Gets a shared <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage)</a> instance created based on configured template path defined in the specified *settingsCategory*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine</a><TLanguage> GetConfiguredEngine(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory = null
)
```

**VB**<br />
``` VB
Public Shared Function GetConfiguredEngine ( 
	Optional settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
) As <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine</a>(Of TLanguage)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine</a><TLanguage>^ GetConfiguredEngine(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory = nullptr
)
```

**F#**<br />
``` F#
static member GetConfiguredEngine : 
        ?settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _settingsCategory = defaultArg settingsCategory null
*)
-> <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine</a><'TLanguage> 

```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.RazorEngine.GetConfiguredEngine = function(settingsCategory);
```


#### Parameters
&nbsp;<dl><dt>settingsCategory (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Settings category to use for template path settings; defaults to "systemSettings".</dd></dl>

#### Return Value
Type: <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine</a>(<a href="T_GSF_Web_Model_RazorEngine_1">*TLanguage*</a>)<br />Shared <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage)</a> instance created based on configured template path.

## See Also


#### Reference
<a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage) Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />