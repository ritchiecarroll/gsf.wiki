# DataContext.GetPrimaryLabelField(*TModel*) Method 
 

Gets the field name targeted as the primary label for the modeled table.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetPrimaryLabelField<TModel>()
where TModel : class, new()

```

**VB**<br />
``` VB
Public Function GetPrimaryLabelField(Of TModel As {Class, New}) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
generic<typename TModel>
where TModel : ref class, gcnew()
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetPrimaryLabelField()
```

**F#**<br />
``` F#
member GetPrimaryLabelField : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>  when 'TModel : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TModel</dt><dd>Modeled database table (or view).</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Field name targeted as the primary label for the modeled table.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_GetPrimaryLabelField">GetPrimaryLabelField Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />