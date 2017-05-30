# DataContext.Table(*TModel*) Method 
 

Gets the table operations for the specified modeled table *TModel*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Data_Model_TableOperations_1">TableOperations</a><TModel> Table<TModel>()
where TModel : class, new()

```

**VB**<br />
``` VB
Public Function Table(Of TModel As {Class, New}) As <a href="T_GSF_Data_Model_TableOperations_1">TableOperations</a>(Of TModel)
```

**C++**<br />
``` C++
public:
generic<typename TModel>
where TModel : ref class, gcnew()
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations</a><TModel>^ Table()
```

**F#**<br />
``` F#
member Table : unit -> <a href="T_GSF_Data_Model_TableOperations_1">TableOperations</a><'TModel>  when 'TModel : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_TableOperations_1">TableOperations</a>(*TModel*)<br />Table operations for the specified modeled table *TModel*.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_Table">Table Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />