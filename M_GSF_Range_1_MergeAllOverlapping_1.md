# Range(*T*).MergeAllOverlapping Method (IEnumerable(Range(*T*)), IComparer(*T*))
 

Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><T>> MergeAllOverlapping(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><T>> ranges,
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T> comparer
)
```

**VB**<br />
``` VB
Public Shared Function MergeAllOverlapping ( 
	ranges As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Range_1">Range</a>(Of T)),
	comparer As <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a>(Of T)
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_Range_1">Range</a>(Of T))
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><T>^>^ MergeAllOverlapping(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><T>^>^ ranges, 
	<a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><T>^ comparer
)
```

**F#**<br />
``` F#
static member MergeAllOverlapping : 
        ranges : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><'T>> * 
        comparer : <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">IComparer</a><'T> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_Range_1">Range</a><'T>> 

```

**JavaScript**<br />
``` JavaScript
GSF.Range.MergeAllOverlapping = function(ranges, comparer);
```


#### Parameters
&nbsp;<dl><dt>ranges</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Range_1">Range</a>(<a href="T_GSF_Range_1">*T*</a>))<br />The collection of ranges.</dd><dt>comparer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8ehhxeaf" target="_blank">System.Collections.Generic.IComparer</a>(<a href="T_GSF_Range_1">*T*</a>)<br />The comparer used to compare objects of type *T*.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="T_GSF_Range_1">Range</a>(<a href="T_GSF_Range_1">*T*</a>))<br />The collection of merged ranges.

## Remarks
This method does not preserve the order of the source collection.

## See Also


#### Reference
<a href="T_GSF_Range_1">Range(T) Class</a><br /><a href="Overload_GSF_Range_1_MergeAllOverlapping">MergeAllOverlapping Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />