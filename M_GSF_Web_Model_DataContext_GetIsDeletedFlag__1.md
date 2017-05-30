# DataContext.GetIsDeletedFlag(*TModel*) Method 
 

Gets the field name targeted to mark a record as deleted.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetIsDeletedFlag<TModel>()
where TModel : class, new()

```

**VB**<br />
``` VB
Public Function GetIsDeletedFlag(Of TModel As {Class, New}) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
generic<typename TModel>
where TModel : ref class, gcnew()
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetIsDeletedFlag()
```

**F#**<br />
``` F#
member GetIsDeletedFlag : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>  when 'TModel : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Field name targeted to mark a record as deleted.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_GetIsDeletedFlag">GetIsDeletedFlag Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />