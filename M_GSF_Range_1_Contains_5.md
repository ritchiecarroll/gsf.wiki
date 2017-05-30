# Range(*T*).Contains Method (*T*, Comparison(*T*))
 

Determines whether the range contains the given value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Contains(
	T value,
	<a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><T> comparison
)
```

**VB**<br />
``` VB
Public Function Contains ( 
	value As T,
	comparison As <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Contains(
	T value, 
	<a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><T>^ comparison
)
```

**F#**<br />
``` F#
member Contains : 
        value : 'T * 
        comparison : <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function Contains(value, comparison);
```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_Range_1">*T*</a><br />The value to be compared with.</dd><dt>comparison</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">System.Comparison</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The comparison used to compare objects of type *T*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />True if the value exists within the range; false otherwise.

## See Also


#### Reference
<a href="T_GSF_Range_1">Range(T) Class</a><br /><a href="Overload_GSF_Range_1_Contains">Contains Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />