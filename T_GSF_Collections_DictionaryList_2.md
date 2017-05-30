# DictionaryList(*TKey*, *TValue*) Class
 

Represents a sorted dictionary style list that supports <a href="http://msdn2.microsoft.com/en-us/library/30ft6hw7" target="_blank">IList</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Collections.DictionaryList(TKey, TValue)<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DictionaryList<TKey, TValue> : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>, <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>

```

**VB**<br />
``` VB
Public Class DictionaryList(Of TKey, TValue)
	Implements <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)), 
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)), <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a>(Of TKey, TValue)), 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>, <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a>(Of TKey, TValue)
```

**C++**<br />
``` C++
generic<typename TKey, typename TValue>
public ref class DictionaryList : <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><TKey, TValue>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>, <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><TKey, TValue>
```

**F#**<br />
``` F#
type DictionaryList<'TKey, 'TValue> =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/5tbh8a42" target="_blank">KeyValuePair</a><'TKey, 'TValue>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/h1x9x1b1" target="_blank">IEnumerable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary</a><'TKey, 'TValue>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TKey</dt><dd>Generic key type.</dd><dt>TValue</dt><dd>Generic value type.</dd></dl>&nbsp;
The DictionaryList(TKey, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2__ctor">DictionaryList(TKey, TValue)</a></td><td>
Creates a new DictionaryList(TKey, TValue).</td></tr></table>&nbsp;
<a href="#dictionarylist(*tkey*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DictionaryList_2_Count">Count</a></td><td>
Gets the number of elements contained in the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DictionaryList_2_IsReadOnly">IsReadOnly</a></td><td>
Gets a value indicating whether the DictionaryList(TKey, TValue) is read-only.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DictionaryList_2_Item">Item(Int32)</a></td><td>
Gets or sets the element at the specified index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DictionaryList_2_Item_1">Item(TKey)</a></td><td>
Gets or sets the element with the specified key.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DictionaryList_2_Keys">Keys</a></td><td>
Gets an <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> containing the keys of the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_DictionaryList_2_Values">Values</a></td><td>
Gets an <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> containing the values in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.</td></tr></table>&nbsp;
<a href="#dictionarylist(*tkey*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Add">Add(KeyValuePair(TKey, TValue))</a></td><td>
Adds an item to the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Add_1">Add(TKey, TValue)</a></td><td>
Adds an element with the provided key and value to the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Clear">Clear</a></td><td>
Removes all items from the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Contains">Contains</a></td><td>
Determines whether the DictionaryList(TKey, TValue) contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_ContainsKey">ContainsKey</a></td><td>
Determines whether the DictionaryList(TKey, TValue) contains an element with the specified key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_ContainsValue">ContainsValue</a></td><td>
Determines whether the DictionaryList(TKey, TValue) contains a specific value.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_CopyTo">CopyTo</a></td><td>
Copies the elements of the DictionaryList(TKey, TValue) to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_IndexOf">IndexOf</a></td><td>
Determines the index of a specific item in the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_IndexOfKey">IndexOfKey</a></td><td>
Searches for the specified key and returns the zero-based index within the entire DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_IndexOfValue">IndexOfValue</a></td><td>
Searches for the specified value and returns the zero-based index of the first occurrence within the entire DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Insert">Insert</a></td><td>
Inserts an item to the DictionaryList(TKey, TValue) at the specified index.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Remove">Remove(KeyValuePair(TKey, TValue))</a></td><td>
Removes the first occurrence of a specific object from the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_Remove_1">Remove(TKey)</a></td><td>
Removes the element with the specified key from the DictionaryList(TKey, TValue).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_RemoveAt">RemoveAt</a></td><td>
Removes the DictionaryList(TKey, TValue) item at the specified index.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_DictionaryList_2_TryGetValue">TryGetValue</a></td><td>
Gets the value associated with the specified key.</td></tr></table>&nbsp;
<a href="#dictionarylist(*tkey*,-*tvalue*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddRange__1">AddRange(KeyValuePair(TKey, TValue))</a></td><td>
Adds the specified *items* to the *collection*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_AllParallel__1">AllParallel(KeyValuePair(TKey, TValue))</a></td><td>
Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_DistinctBy__2">DistinctBy(KeyValuePair(TKey, TValue), TKey)</a></td><td>
Returns only the elements whose keys are distinct.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetRange__1">GetRange(KeyValuePair(TKey, TValue))</a></td><td>
Returns elements in the specified range from the *collection*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_IndexOf__1">IndexOf(KeyValuePair(TKey, TValue))</a></td><td>
Returns the index of the first element of the sequence that satisfies a condition or `-1` if no such element is found.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1_1">LoadDelimitedString(KeyValuePair(TKey, TValue))(String, Func(String, KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Appends items parsed from delimited string, created with ToDelimitedString, using the default delimiter ("|") into the given list.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1">LoadDelimitedString(KeyValuePair(TKey, TValue))(String, Char, Func(String, KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Appends items parsed from delimited string, created with ToDelimitedString, into the given list.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1_2">LoadDelimitedString(KeyValuePair(TKey, TValue))(String, String[], Func(String, KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Appends items parsed from delimited string, created with ToDelimitedString, into the given list.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1">Majority(KeyValuePair(TKey, TValue))(Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1_1">Majority(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue), Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2">MajorityBy(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2_1">MajorityBy(KeyValuePair(TKey, TValue), TKey)(KeyValuePair(TKey, TValue), Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1_1">Max(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1">Max(KeyValuePair(TKey, TValue))(IComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MaxBy__2">MaxBy(KeyValuePair(TKey, TValue), TKey)</a></td><td>
Selects the largest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Median__1">Median(KeyValuePair(TKey, TValue))</a></td><td>
Gets the median item(s) from an enumeration, i.e., one return item for odd lengths, two for even lengths.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1_1">Min(KeyValuePair(TKey, TValue))(Func(KeyValuePair(TKey, TValue), KeyValuePair(TKey, TValue), Int32))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1">Min(KeyValuePair(TKey, TValue))(IComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinBy__2">MinBy(KeyValuePair(TKey, TValue), TKey)</a></td><td>
Selects the smallest item from the enumeration.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1">Minority(KeyValuePair(TKey, TValue))(Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1_1">Minority(KeyValuePair(TKey, TValue))(KeyValuePair(TKey, TValue), Boolean, IEqualityComparer(KeyValuePair(TKey, TValue)))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the minority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2">MinorityBy(KeyValuePair(TKey, TValue), TKey)(Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or default type value if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2_1">MinorityBy(KeyValuePair(TKey, TValue), TKey)(KeyValuePair(TKey, TValue), Func(KeyValuePair(TKey, TValue), TKey), Boolean, IEqualityComparer(TKey))</a></td><td>Overloaded.  
Returns the minority value in the collection, or *defaultValue* if no item represents the majority.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Scramble__1">Scramble(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Rearranges all the elements in the list into a highly-random order.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Scramble__1_1">Scramble(KeyValuePair(TKey, TValue))(Int32)</a></td><td>Overloaded.  
Rearranges all the elements in the list into a repeatable pseudo-random order.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1">ToDelimitedString(KeyValuePair(TKey, TValue))()</a></td><td>Overloaded.  
Converts an enumeration to a string, using the default delimiter ("|") that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_1">ToDelimitedString(KeyValuePair(TKey, TValue))(Char)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_2">ToDelimitedString(KeyValuePair(TKey, TValue))(String)</a></td><td>Overloaded.  
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToPagedList__1">ToPagedList(KeyValuePair(TKey, TValue))</a></td><td>
Gets a <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> to paginate *source* enumeration for a given *page* and specified *pageSize*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_Unscramble__1">Unscramble(KeyValuePair(TKey, TValue))</a></td><td>
Rearranges all the elements in the list previously scrambled with <a href="M_GSF_Collections_CollectionExtensions_Scramble__1_1">Scramble(TSource)(IList(TSource), Int32)</a> back into their original order.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_Collections_CollectionExtensions_UpdateRange__1">UpdateRange(KeyValuePair(TKey, TValue))</a></td><td>
Updates *collection* starting at the *index* with the specified *items*.
 (Defined by <a href="T_GSF_Collections_CollectionExtensions">CollectionExtensions</a>.)</td></tr></table>&nbsp;
<a href="#dictionarylist(*tkey*,-*tvalue*)-class">Back to Top</a>

## Remarks

Have you ever needed the quick look-up feature on a Dictionary (e.g., Hashtable), but ended up missing the indexed or sequential access like you have in a list? You may have wondered why the .NET dictionary class doesn’t implement the IList interface which allows this. The reason IDictionary implementations do not normally implement the IList interface is because of ambiguity that is caused when implementing an integer key. For example, if you created a dictionary style class with a key of type "Integer" that actually did implement IList(Of T), you would not be able to access items in the IList interface by index without "casting" the class as IList. This is because the Item property in both the IDictionary and IList would have the same parameters. Note, however, that generics in .NET 2.0 gladly allow a class to implement both IDictionary and IList (even specifying as Integer as the key) so long you as you are happy knowing that the compiler will choose if you access your items by index or key. Given that caveat, there are many times when you need a dictionary style collection but also desire an IList implementation so the class can be used in other ways without conversion. As a result of these needs, we’ve added a generic class to code library called a DictionaryList -- which is essentially just a sorted dictionary style list (i.e., SortedList) that implements the IList(Of T) interface (specifically as IList(Of KeyValuePair(Of TKey, TValue))). You will find all of your convenient expected methods related to both dictionaries and lists; that is, you can look-up items by key or by index. The class works perfectly for any non-Integer based key (e.g., String, custom class, etc.) -- note that specifying an Integer as the key for the class won’t cause an error, but it also will not be very useful. However, you can specify the key for your DictionaryList as a "Long," which allows you to use long integers for keyed look-ups and regular integers for indexed access--the best of both worlds! In summary, I would not change your programming habits to start using this for "my collection for everything," as nothing comes for free; however, if you have a need for a "hybrid" collection class, this fits the bill.

Important note about using an "Integer" as the key for this class: IDictionary implementations do not normally implement the IList interface because of ambiguity that is caused when implementing an integer key. For example, if you implement this class with a key of type "Integer" you will not be able to access items in the queue by index without "casting" the class as IList. This is because the Item property in both the IDictionary and IList would have the same parameters.

Note that prior to the addition of Generics in .NET, the class that performed a similar function was the "NameObjectCollectionBase" in the System.Collections.Specialized namespace which specifically allowed item access by either key or by index. This class is similar in function but instead is a generic class allowing use with any strongly typed key or value.


## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />