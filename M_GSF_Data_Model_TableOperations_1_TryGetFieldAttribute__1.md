# TableOperations(*T*).TryGetFieldAttribute(*TAttribute*) Method (String, *TAttribute*)
 

Attempts to get the specified *attribute* for a field.

**Namespace:**&nbsp;<a href="N_GSF_Data_Model">GSF.Data.Model</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetFieldAttribute<TAttribute>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldName,
	out TAttribute attribute
)
where TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>

```

**VB**<br />
``` VB
Public Function TryGetFieldAttribute(Of TAttribute As <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>) ( 
	fieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	<<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>> ByRef attribute As TAttribute
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
generic<typename TAttribute>
where TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryGetFieldAttribute(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldName, 
	[<a href="http://msdn2.microsoft.com/en-us/library/k8189tfc" target="_blank">OutAttribute</a>] TAttribute% attribute
) sealed
```

**F#**<br />
``` F#
abstract TryGetFieldAttribute : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        attribute : 'TAttribute byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>  when 'TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
override TryGetFieldAttribute : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        attribute : 'TAttribute byref -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a>  when 'TAttribute : <a href="http://msdn2.microsoft.com/en-us/library/e8kc3626" target="_blank">Attribute</a>
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>fieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of field to use for attribute lookup.</dd><dt>attribute</dt><dd>Type: *TAttribute*<br />Attribute that was found, if any.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TAttribute</dt><dd>Type of attribute to attempt to get.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true` if attribute was found; otherwise, `false`.

#### Implements
<a href="M_GSF_Data_Model_ITableOperations_TryGetFieldAttribute__1">ITableOperations.TryGetFieldAttribute(TAttribute)(String, TAttribute)</a><br />

## See Also


#### Reference
<a href="T_GSF_Data_Model_TableOperations_1">TableOperations(T) Class</a><br /><a href="Overload_GSF_Data_Model_TableOperations_1_TryGetFieldAttribute">TryGetFieldAttribute Overload</a><br /><a href="N_GSF_Data_Model">GSF.Data.Model Namespace</a><br />