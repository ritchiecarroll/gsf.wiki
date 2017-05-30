# Range(*T*).Contains Method (Range(*T*), IComparer(*T*))
 

Determines whether the range contains the given range.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Contains(
	<a href="T_GSF_Range_1">Range</a><T> range,
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T> comparer
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	range As <a href="T_GSF_Range_1">Range</a>(Of T),
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Contains(
	<a href="T_GSF_Range_1">Range</a><T>^ range, 
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T>^ comparer
)
```

**F#**<br />
``` F#
member Contains : 
        range : <a href="T_GSF_Range_1">Range</a><'T> * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Contains(range, comparer);
```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_GSF_Range_1">GSF.Range</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The range to be compared with.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The comparer used to compare objects of type *T*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the given range exists within this range; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Range_1">Range(T) Class</a><br /><a href="Overload_GSF_Range_1_Contains">Contains Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />