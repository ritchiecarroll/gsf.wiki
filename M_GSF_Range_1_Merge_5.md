# Range(*T*).Merge Method (IEnumerable(Range(*T*)), Comparison(*T*))
 

Merges all ranges in a collection of ranges.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Range_1">Range</a><T> Merge(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><T>> ranges,
	<a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><T> comparison
)
```

**VB**<br />
``` VB
Public Shared Function Merge ( 
	ranges As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Range_1">Range</a>(Of T)),
	comparison As <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a>(Of T)
) As <a href="T_GSF_Range_1">Range</a>(Of T)
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Range_1">Range</a><T>^ Merge(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><T>^>^ ranges, 
	<a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><T>^ comparison
)
```

**F#**<br />
``` F#
static member Merge : 
        ranges : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><'T>> * 
        comparison : <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">Comparison</a><'T> -> <a href="T_GSF_Range_1">Range</a><'T> 

```

**JavaScript**<br />
``` JavaScript
GSF.Range.Merge = function(ranges, comparison);
```


#### Parameters
&nbsp;<dl><dt>ranges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Range_1">Range</a>(<a href="T_GSF_Range_1">*T*</a>))<br />The collection of ranges to be merged.</dd><dt>comparison</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/tfakywbh" target="_blank">System.Comparison</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The comparison used to compare objects of type *T*.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Range_1">Range</a>(<a href="T_GSF_Range_1">*T*</a>)<br />A range that is the result of merging all ranges in the collection.

## See Also


#### Reference
<a href="T_GSF_Range_1">Range(T) Class</a><br /><a href="Overload_GSF_Range_1_Merge">Merge Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />