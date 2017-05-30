# DataContext.RenderViewModelConfiguration(*TModel*, *THub*) Method (Object, String, String, Object[])
 

Renders client-side configuration script for paged view model.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> RenderViewModelConfiguration<TModel, THub>(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> viewBag,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> defaultSortField = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> hubScriptName = null,
	params <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] parentKeys
)
where TModel : class, new()
where THub : new(), <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**VB**<br />
``` VB
Public Function RenderViewModelConfiguration(Of TModel As {Class, New}, THub As {New, <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>}) ( 
	viewBag As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>,
	Optional defaultSortField As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional hubScriptName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	ParamArray parentKeys As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
generic<typename TModel, typename THub>
where TModel : ref class, gcnew()
where THub : gcnew(), <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a><a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ RenderViewModelConfiguration(
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ viewBag, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ defaultSortField = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ hubScriptName = nullptr, 
	... array<<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ parentKeys
)
```

**F#**<br />
``` F#
member RenderViewModelConfiguration : 
        viewBag : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> * 
        ?defaultSortField : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?hubScriptName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        parentKeys : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>[] 
(* Defaults:
        let _defaultSortField = defaultArg defaultSortField null
        let _hubScriptName = defaultArg hubScriptName null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>  when 'TModel : not struct, new() when 'THub : new() and <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>viewBag</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />ViewBag for the view.</dd><dt>defaultSortField (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Default sort field name, defaults to first primary key field. Prefix field name with a minus, i.e., '-', to default to descending sort.</dd><dt>hubScriptName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Javascript hub name, defaults to camel-cased *THub* type name.</dd><dt>parentKeys</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a>[]<br />Primary keys values of the parent record to load.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd><dt>THub</dt><dd>SignalR hub that implements <a href="T_GSF_Web_Hubs_IRecordOperationsHub">IRecordOperationsHub</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Rendered paged view model configuration script.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_RenderViewModelConfiguration">RenderViewModelConfiguration Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />