# DataContext.AddFieldValueInitializer(*TModel*) Method (String)
 

Adds a new field value initializer based on modeled table field attributes.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void AddFieldValueInitializer<TModel>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldName
)
where TModel : class, new()

```

**VB**<br />
``` VB
Public Sub AddFieldValueInitializer(Of TModel As {Class, New}) ( 
	fieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
generic<typename TModel>
where TModel : ref class, gcnew()
void AddFieldValueInitializer(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldName
)
```

**F#**<br />
``` F#
member AddFieldValueInitializer : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit  when 'TModel : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>fieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name (as defined in model).</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>\[Missing <typeparam name="TModel"/> documentation for "M:GSF.Web.Model.DataContext.AddFieldValueInitializer``1(System.String)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_AddFieldValueInitializer">AddFieldValueInitializer Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />