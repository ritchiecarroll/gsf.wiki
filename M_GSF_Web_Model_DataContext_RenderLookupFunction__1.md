# DataContext.RenderLookupFunction(*TModel*) Method 
 

Renders client-side Javascript function for looking up single values from a table.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> RenderLookupFunction<TModel>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> valueFieldName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> keyFieldName = "ID",
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> lookupFunctionName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> arrayName = null
)
where TModel : class, new()

```

**VB**<br />
``` VB
Public Function RenderLookupFunction(Of TModel As {Class, New}) ( 
	valueFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional keyFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "ID",
	Optional lookupFunctionName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional arrayName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
generic<typename TModel>
where TModel : ref class, gcnew()
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ RenderLookupFunction(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ valueFieldName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ keyFieldName = L"ID", 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ lookupFunctionName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ arrayName = nullptr
)
```

**F#**<br />
``` F#
member RenderLookupFunction : 
        valueFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?keyFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?lookupFunctionName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?arrayName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _keyFieldName = defaultArg keyFieldName "ID"
        let _lookupFunctionName = defaultArg lookupFunctionName null
        let _arrayName = defaultArg arrayName null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>  when 'TModel : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>valueFieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Table field name as defined in the table.</dd><dt>keyFieldName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of primary key field, defaults to "ID".</dd><dt>lookupFunctionName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of lookup function, defaults to lookup + *TModel* name + *valueFieldName* + Value.</dd><dt>arrayName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of value array, defaults to camel cased *TModel* name + *valueFieldName* + Values.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Client-side Javascript lookup function.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />