# Range(*T*).Merge Method (Range(*T*), IComparer(*T*))
 

Merges two ranges into one range that fully encompasses both ranges.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Range_1">Range</a><T> Merge(
	<a href="T_GSF_Range_1">Range</a><T> range,
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T> comparer
)
```

**VB**<br />
``` VB
Public Function Merge ( 
	range As <a href="T_GSF_Range_1">Range</a>(Of T),
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(Of T)
) As <a href="T_GSF_Range_1">Range</a>(Of T)
```

**C++**<br />
``` C++
public:
<a href="T_GSF_Range_1">Range</a><T>^ Merge(
	<a href="T_GSF_Range_1">Range</a><T>^ range, 
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T>^ comparer
)
```

**F#**<br />
``` F#
member Merge : 
        range : <a href="T_GSF_Range_1">Range</a><'T> * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> <a href="T_GSF_Range_1">Range</a><'T> 

```

**JavaScript**<br />
``` JavaScript
function Merge(range, comparer);
```


#### Parameters
&nbsp;<dl><dt>range</dt><dd>Type: <a href="T_GSF_Range_1">GSF.Range</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The range to be merged with this one.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The comparer used to compare objects of type *T*.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Range_1">Range</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The range that fully encompasses the merged ranges.

## See Also


#### Reference
<a href="T_GSF_Range_1">Range(T) Class</a><br /><a href="Overload_GSF_Range_1_Merge">Merge Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />