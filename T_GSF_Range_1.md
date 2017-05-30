# Range(*T*) Class
 

Represents a range of values with a start and end value.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Range(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_IO_Outage">GSF.IO.Outage</a><br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Range<T>

```

**VB**<br />
``` VB
Public Class Range(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class Range
```

**F#**<br />
``` F#
type Range<'T> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>\[Missing <typeparam name="T"/> documentation for "T:GSF.Range`1"\]</dd></dl>&nbsp;
The Range(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1__ctor">Range(T)</a></td><td>
Creates a new instance of the Range(T) class using the default comparer.</td></tr></table>&nbsp;
<a href="#range(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Range_1_End">End</a></td><td>
Gets the end value of the range.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Range_1_Start">Start</a></td><td>
Gets the start value of the range.</td></tr></table>&nbsp;
<a href="#range(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_3">Contains(T)</a></td><td>
Determines whether the range contains the given value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains">Contains(Range(T))</a></td><td>
Determines whether the range contains the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_4">Contains(T, IComparer(T))</a></td><td>
Determines whether the range contains the given value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_5">Contains(T, Comparison(T))</a></td><td>
Determines whether the range contains the given value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_1">Contains(Range(T), IComparer(T))</a></td><td>
Determines whether the range contains the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_2">Contains(Range(T), Comparison(T))</a></td><td>
Determines whether the range contains the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Merge">Merge(Range(T))</a></td><td>
Merges two ranges into one range that fully encompasses both ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_Merge_3">Merge(IEnumerable(Range(T)))</a></td><td>
Merges all ranges in a collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Merge_1">Merge(Range(T), IComparer(T))</a></td><td>
Merges two ranges into one range that fully encompasses both ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Merge_2">Merge(Range(T), Comparison(T))</a></td><td>
Merges two ranges into one range that fully encompasses both ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_Merge_4">Merge(IEnumerable(Range(T)), Comparer(T))</a></td><td>
Merges all ranges in a collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_Merge_5">Merge(IEnumerable(Range(T)), Comparison(T))</a></td><td>
Merges all ranges in a collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_MergeAllOverlapping">MergeAllOverlapping(IEnumerable(Range(T)))</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_MergeAllOverlapping_1">MergeAllOverlapping(IEnumerable(Range(T)), IComparer(T))</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_MergeAllOverlapping_2">MergeAllOverlapping(IEnumerable(Range(T)), Comparison(T))</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_MergeConsecutiveOverlapping">MergeConsecutiveOverlapping(IEnumerable(Range(T)))</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_MergeConsecutiveOverlapping_1">MergeConsecutiveOverlapping(IEnumerable(Range(T)), IComparer(T))</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Range_1_MergeConsecutiveOverlapping_2">MergeConsecutiveOverlapping(IEnumerable(Range(T)), Comparison(T))</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of ranges.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Overlaps">Overlaps(Range(T))</a></td><td>
Determines whether the range overlaps with the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Overlaps_1">Overlaps(Range(T), IComparer(T))</a></td><td>
Determines whether the range overlaps with the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Overlaps_2">Overlaps(Range(T), Comparison(T))</a></td><td>
Determines whether the range overlaps with the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#range(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#range(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />