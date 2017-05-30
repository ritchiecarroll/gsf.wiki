# CollectionExtensions Class
 

Defines extension functions related to manipulation of arrays and collections.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Collections.CollectionExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class CollectionExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class CollectionExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class CollectionExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type CollectionExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Collections.CollectionExtensions = function();

Type.createClass(
	'GSF.Collections.CollectionExtensions');
```

The CollectionExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddOrUpdate__2">AddOrUpdate(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddOrUpdate__2_2">AddOrUpdate(TKey, TValue)(IDictionary(TKey, TValue), TKey, TValue)</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddOrUpdate__2_1">AddOrUpdate(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue), Func(TKey, TValue, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddOrUpdate__2_3">AddOrUpdate(TKey, TValue)(IDictionary(TKey, TValue), TKey, TValue, Func(TKey, TValue, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist, or updates a key/value pair in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key already exists.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_AddRange__1">AddRange(T)</a></td><td>
Adds the specified *items* to the *collection*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_All">All</a></td><td>
Returns `true` if all items in <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a> are equal to *value*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_AllParallel__1">AllParallel(TSource)</a></td><td>
Determines whether all elements of a sequence satisfy a condition with each item being tested in parallel.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Any">Any</a></td><td>
Returns `true` if any item in <a href="http://msdn2.microsoft.com/en-us/library/x3we7ff2" target="_blank">BitArray</a> is equal to *value*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_CompareTo__1">CompareTo(TSource)</a></td><td>
Compares two arrays.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Copy__1">Copy(T)</a></td><td>
Returns a copy of the <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_DistinctBy__2">DistinctBy(TSource, TKey)</a></td><td>
Returns only the elements whose keys are distinct.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetOrAdd__2">GetOrAdd(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetOrAdd__2_1">GetOrAdd(TKey, TValue)(IDictionary(TKey, TValue), TKey, TValue)</a></td><td>
Adds a key/value pair to the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a> if the key does not already exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetOrDefault__2">GetOrDefault(TKey, TValue)(IDictionary(TKey, TValue), TKey)</a></td><td>
Attempts to get the value for the given key and returns the default value instead if the key does not exist in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetOrDefault__2_1">GetOrDefault(TKey, TValue)(IDictionary(TKey, TValue), TKey, Func(TKey, TValue))</a></td><td>
Attempts to get the value for the given key and returns the default value instead if the key does not exist in the <a href="http://msdn2.microsoft.com/en-us/library/s4ys34ea" target="_blank">IDictionary(TKey, TValue)</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_GetRange__1">GetRange(T)</a></td><td>
Returns elements in the specified range from the *collection*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_IndexOf__1">IndexOf(T)</a></td><td>
Returns the index of the first element of the sequence that satisfies a condition or `-1` if no such element is found.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1_1">LoadDelimitedString(TSource)(IList(TSource), String, Func(String, TSource))</a></td><td>
Appends items parsed from delimited string, created with ToDelimitedString, using the default delimiter ("|") into the given list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1">LoadDelimitedString(TSource)(IList(TSource), String, Char, Func(String, TSource))</a></td><td>
Appends items parsed from delimited string, created with ToDelimitedString, into the given list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_LoadDelimitedString__1_2">LoadDelimitedString(TSource)(IList(TSource), String, String[], Func(String, TSource))</a></td><td>
Appends items parsed from delimited string, created with ToDelimitedString, into the given list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1">Majority(T)(IEnumerable(T), Boolean, IEqualityComparer(T))</a></td><td>
Returns the majority value in the collection, or default type value if no item represents the majority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Majority__1_1">Majority(T)(IEnumerable(T), T, Boolean, IEqualityComparer(T))</a></td><td>
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2">MajorityBy(TSource, TKey)(IEnumerable(TSource), Func(TSource, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>
Returns the majority value in the collection, or default type value if no item represents the majority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_MajorityBy__2_1">MajorityBy(TSource, TKey)(IEnumerable(TSource), TSource, Func(TSource, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>
Returns the majority value in the collection, or *defaultValue* if no item represents the majority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1">Max(TSource)(IEnumerable(TSource), IComparer(TSource))</a></td><td>
Returns the largest item from the enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Max__1_1">Max(TSource)(IEnumerable(TSource), Func(TSource, TSource, Int32))</a></td><td>
Returns the largest item from the enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_MaxBy__2">MaxBy(TSource, TKey)</a></td><td>
Selects the largest item from the enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Median__1">Median(T)</a></td><td>
Gets the median item(s) from an enumeration, i.e., one return item for odd lengths, two for even lengths.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Merge__3_1">Merge(T, TKey, TValue)(T, IDictionary(TKey, TValue)[])</a></td><td>
Merges elements of multiple dictionaries into a single dictionary with no duplicate key values overwritten.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Merge__3">Merge(T, TKey, TValue)(T, Boolean, IDictionary(TKey, TValue)[])</a></td><td>
Merges elements of multiple dictionaries into a single dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1">Min(TSource)(IEnumerable(TSource), IComparer(TSource))</a></td><td>
Returns the smallest item from the enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Min__1_1">Min(TSource)(IEnumerable(TSource), Func(TSource, TSource, Int32))</a></td><td>
Returns the smallest item from the enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinBy__2">MinBy(TSource, TKey)</a></td><td>
Selects the smallest item from the enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1">Minority(T)(IEnumerable(T), Boolean, IEqualityComparer(T))</a></td><td>
Returns the minority value in the collection, or default type value if no item represents the minority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Minority__1_1">Minority(T)(IEnumerable(T), T, Boolean, IEqualityComparer(T))</a></td><td>
Returns the minority value in the collection, or *defaultValue* if no item represents the minority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2">MinorityBy(TSource, TKey)(IEnumerable(TSource), Func(TSource, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>
Returns the minority value in the collection, or default type value if no item represents the majority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_MinorityBy__2_1">MinorityBy(TSource, TKey)(IEnumerable(TSource), TSource, Func(TSource, TKey), Boolean, IEqualityComparer(TKey))</a></td><td>
Returns the minority value in the collection, or *defaultValue* if no item represents the majority.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Scramble__1">Scramble(TSource)(IList(TSource))</a></td><td>
Rearranges all the elements in the list into a highly-random order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Scramble__1_1">Scramble(TSource)(IList(TSource), Int32)</a></td><td>
Rearranges all the elements in the list into a repeatable pseudo-random order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1">ToDelimitedString(TSource)(IEnumerable(TSource))</a></td><td>
Converts an enumeration to a string, using the default delimiter ("|") that can later be converted back to a list using LoadDelimitedString.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_1">ToDelimitedString(TSource)(IEnumerable(TSource), Char)</a></td><td>
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDelimitedString__1_2">ToDelimitedString(TSource)(IEnumerable(TSource), String)</a></td><td>
Converts an enumeration to a string that can later be converted back to a list using LoadDelimitedString.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToDictionary">ToDictionary</a></td><td>
Converts a name/value collection to a dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_ToPagedList__1">ToPagedList(T)</a></td><td>
Gets a <a href="T_GSF_Collections_PagedList_1">PagedList(T)</a> to paginate *source* enumeration for a given *page* and specified *pageSize*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_Unscramble__1">Unscramble(TSource)</a></td><td>
Rearranges all the elements in the list previously scrambled with <a href="M_GSF_Collections_CollectionExtensions_Scramble__1_1">Scramble(TSource)(IList(TSource), Int32)</a> back into their original order.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Collections_CollectionExtensions_UpdateRange__1">UpdateRange(T)</a></td><td>
Updates *collection* starting at the *index* with the specified *items*.</td></tr></table>&nbsp;
<a href="#collectionextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Collections">GSF.Collections Namespace</a><br />