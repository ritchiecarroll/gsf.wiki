# IndexedArray(*T*) Class
 

A self growing array of items. This class is thread safe.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Collection.IndexedArray(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_Collection">GSF.Collection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class IndexedArray<T> : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>, 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>

```

**VB**<br />
``` VB
Public NotInheritable Class IndexedArray(Of T)
	Implements <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T), <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**C++**<br />
``` C++
generic<typename T>
public ref class IndexedArray sealed : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>, 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type IndexedArray<'T> =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T>
        interface <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd /></dl>&nbsp;
The IndexedArray(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collection_IndexedArray_1__ctor">IndexedArray(T)()</a></td><td>
Creates an IndexedArray(T).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collection_IndexedArray_1__ctor_1">IndexedArray(T)(T)</a></td><td>
Creates an IndexedArray(T).</td></tr></table>&nbsp;
<a href="#indexedarray(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collection_IndexedArray_1_Item">Item</a></td><td>
Gets/Sets the items in this array. Returns the default(t) if the item does not exist, or default(t) is the item in the list.</td></tr></table>&nbsp;
<a href="#indexedarray(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collection_IndexedArray_1_Clear">Clear</a></td><td>
Sets all items to their default value</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#indexedarray(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AllParallel__1">AllParallel(T)</a></td><td>
Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_DistinctBy__2">DistinctBy(T, TKey)</a></td><td>
Returns only the elements whose keys are distinct.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1">Majority(T)(Boolean, IEqualityComparer(T))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1_1">Majority(T)(T, Boolean, IEqualityComparer(T))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2">MajorityBy(T, TKey)(Func(T, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2_1">MajorityBy(T, TKey)(T, Func(T, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1_1">Max(T)(Func(T, T, Int32))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1">Max(T)(IComparer(T))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MaxBy__2">MaxBy(T, TKey)</a></td><td>
Selects the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Median__1">Median(T)</a></td><td>
Gets the median item(s) from an enumeration, i.e., one return item for odd lengths, two for even lengths.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1_1">Min(T)(Func(T, T, Int32))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1">Min(T)(IComparer(T))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinBy__2">MinBy(T, TKey)</a></td><td>
Selects the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1">Minority(T)(Boolean, IEqualityComparer(T))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1_1">Minority(T)(T, Boolean, IEqualityComparer(T))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2">MinorityBy(T, TKey)(Func(T, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2_1">MinorityBy(T, TKey)(T, Func(T, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1">ToDelimitedString(T)()</a></td><td>Overloaded.  
Converts an enumeration to a string, using the default delimiter ("|") that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_1">ToDelimitedString(T)(Char)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_2">ToDelimitedString(T)(String)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToPagedList__1">ToPagedList(T)</a></td><td>
Gets a <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> to paginate *source* enumeration for a given *page* and specified *pageSize*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#indexedarray(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Collection">GSF.Collection Namespace</a><br />