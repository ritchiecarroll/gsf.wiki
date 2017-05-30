# ListCollection(*T*) Class
 

A faster and functionally equivalent implementation of <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">System.Collections.ObjectModel.Collection</a>(*T*)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Collections.ListCollection(T)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">GSF.PhasorProtocols.ChannelCollectionBase(T)</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Adapters_AdapterCollectionBase_1">GSF.TimeSeries.Adapters.AdapterCollectionBase(T)</a><br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ListCollection<T> : <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a><T>, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>, <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">IList</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/b1ht6113" target="_blank">ICollection</a>, <a href="http://msdn2.microsoft.com/en-us/library/hh192385" target="_blank">IReadOnlyList</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/hh881542" target="_blank">IReadOnlyCollection</a><T>

```

**VB**<br />
``` VB
Public Class ListCollection(Of T)
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(Of T)
	Implements <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of T), <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of T), 
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T), <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>, <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">IList</a>, <a href="http://msdn2.microsoft.com/en-us/library/b1ht6113" target="_blank">ICollection</a>, <a href="http://msdn2.microsoft.com/en-us/library/hh192385" target="_blank">IReadOnlyList</a>(Of T), 
	<a href="http://msdn2.microsoft.com/en-us/library/hh881542" target="_blank">IReadOnlyCollection</a>(Of T)
```

**C++**<br />
``` C++
generic<typename T>
public ref class ListCollection : public <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a><T>, 
	<a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>, <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">IList</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/b1ht6113" target="_blank">ICollection</a>, <a href="http://msdn2.microsoft.com/en-us/library/hh192385" target="_blank">IReadOnlyList</a><T>, <a href="http://msdn2.microsoft.com/en-us/library/hh881542" target="_blank">IReadOnlyCollection</a><T>
```

**F#**<br />
``` F#
type ListCollection<'T> =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a><'T>
        interface <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><'T>
        interface <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><'T>
        interface <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T>
        interface <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">IList</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/b1ht6113" target="_blank">ICollection</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/hh192385" target="_blank">IReadOnlyList</a><'T>
        interface <a href="http://msdn2.microsoft.com/en-us/library/hh881542" target="_blank">IReadOnlyCollection</a><'T>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the element in the collection</dd></dl>&nbsp;
The ListCollection(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1__ctor">ListCollection(T)()</a></td><td>
Creates a ListCollection(T)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1__ctor_1">ListCollection(T)(List(T))</a></td><td>
Creates a ListCollection(T)</td></tr></table>&nbsp;
<a href="#listcollection(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ListCollection_1_Count">Count</a></td><td>
Gets the number of elements contained in the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ListCollection_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Collections_ListCollection_1_Items">Items</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> wrapper around the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.</td></tr></table>&nbsp;
<a href="#listcollection(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Add">Add</a></td><td>
Adds an item to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Clear">Clear</a></td><td>
Removes all items from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ListCollection_1_ClearItems">ClearItems</a></td><td>
Removes all elements from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms132406" target="_blank">Collection(T).ClearItems()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Contains">Contains</a></td><td>
Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_CopyTo">CopyTo</a></td><td>
Copies the elements of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_IndexOf">IndexOf</a></td><td>
Determines the index of a specific item in the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Insert">Insert</a></td><td>
Inserts an item to the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> at the specified index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ListCollection_1_InsertItem">InsertItem</a></td><td>
Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms132412" target="_blank">Collection(T).InsertItem(Int32, T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Remove">Remove</a></td><td>
Removes the first occurrence of a specific object from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_RemoveAt">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ListCollection_1_RemoveItem">RemoveItem</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms132415" target="_blank">Collection(T).RemoveItem(Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Collections_ListCollection_1_SetItem">SetItem</a></td><td>
Replaces the element at the specified index.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms132416" target="_blank">Collection(T).SetItem(Int32, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#listcollection(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddRange__1">AddRange(T)</a></td><td>
Adds the specified *items* to the *collection*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AllParallel__1">AllParallel(T)</a></td><td>
Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_DistinctBy__2">DistinctBy(T, TKey)</a></td><td>
Returns only the elements whose keys are distinct.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetRange__1">GetRange(T)</a></td><td>
Returns elements in the specified range from the *collection*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_IndexOf__1">IndexOf(T)</a></td><td>
Returns the index of the first element of the sequence that satisfies a condition or `-1` if no such element is found.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1_1">LoadDelimitedString(T)(String, Func(String, T))</a></td><td>Overloaded.  
Appends items parsed from delimited string, created with ToDelimitedString, using the default delimiter ("|") into the given list.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1">LoadDelimitedString(T)(String, Char, Func(String, T))</a></td><td>Overloaded.  
Appends items parsed from delimited string, created with ToDelimitedString, into the given list.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1_2">LoadDelimitedString(T)(String, String[], Func(String, T))</a></td><td>Overloaded.  
Appends items parsed from delimited string, created with ToDelimitedString, into the given list.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1">Majority(T)(Boolean, IEqualityComparer(T))</a></td><td>Overloaded.  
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
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Scramble__1">Scramble(T)()</a></td><td>Overloaded.  
Rearranges all the elements in the list into a highly-random order.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Scramble__1_1">Scramble(T)(Int32)</a></td><td>Overloaded.  
Rearranges all the elements in the list into a repeatable pseudo-random order.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1">ToDelimitedString(T)()</a></td><td>Overloaded.  
Converts an enumeration to a string, using the default delimiter ("|") that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_1">ToDelimitedString(T)(Char)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_2">ToDelimitedString(T)(String)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToPagedList__1">ToPagedList(T)</a></td><td>
Gets a <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> to paginate *source* enumeration for a given *page* and specified *pageSize*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Unscramble__1">Unscramble(T)</a></td><td>
Rearranges all the elements in the list previously scrambled with <a href="M_GSF_Collections_CollectionExtensions_Scramble__1_1">Scramble(TSource)(IList(TSource), Int32)</a> back into their original order.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_UpdateRange__1">UpdateRange(T)</a></td><td>
Updates *collection* starting at the *index* with the specified *items*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#listcollection(*t*)-class">Back to Top</a>

## Remarks

<a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> is based upon an <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>. This means any simple call to the class is a function call that cannot be in-lined. This implementation forces the underlying item to be <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> and shadows many of the methods to call <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> instead of <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>.

Since this class references the same underlying <a href="http://msdn2.microsoft.com/en-us/library/6sh2ey19" target="_blank">List(T)</a> object, it can be successfully implemented as a ListCollection(T) or casted it its underlying type <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.

Profiling this class yield a ForEach loop and For loop that executes between 2-4 times faster than <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>. This depends on the number of items in the list. The fewer the faster. Other operations such as Add/Insert/Remove are closer to 50% faster. Count is now in-lined (~20 times faster).

This performance is negated if accessing this class via the IList interface. When possible, use only strongly typed names.


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />