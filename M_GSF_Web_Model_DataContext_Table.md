# DataContext.Table Method (Type)
 

Gets the table operations for the specified modeled table type *model*.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a> Table(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> model
)
```

**VB**<br />
``` VB
Public Function Table ( 
	model As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>
) As <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a>
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a>^ Table(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ model
)
```

**F#**<br />
``` F#
member Table : 
        model : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> -> <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a> 

```

**JavaScript**<br />
``` JavaScript
function Table(model);
```


#### Parameters
&nbsp;<dl><dt>model</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Modeled database table (or view) type.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Data_Model_ITableOperations">ITableOperations</a><br />Table operations for the specified modeled table type *model*.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_Table">Table Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />