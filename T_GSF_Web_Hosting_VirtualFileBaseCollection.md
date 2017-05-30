# VirtualFileBaseCollection Class
 

A strongly typed <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a> where each element is a <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a> and is keyed off of the <a href="http://msdn2.microsoft.com/en-us/library/c997a0bw" target="_blank">VirtualPath</a> property.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">System.Collections.ObjectModel.Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">System.Collections.ObjectModel.KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Web.Hosting.VirtualFileBaseCollection<br />
**Namespace:**&nbsp;<a href="N_GSF_Web_Hosting">GSF.Web.Hosting</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class VirtualFileBaseCollection : <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>>
```

**VB**<br />
``` VB
Public Class VirtualFileBaseCollection
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>)
```

**C++**<br />
``` C++
public ref class VirtualFileBaseCollection : public <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>^>
```

**F#**<br />
``` F#
type VirtualFileBaseCollection =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Hosting.VirtualFileBaseCollection = function();

Type.createClass(
	'GSF.Web.Hosting.VirtualFileBaseCollection',
	<a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection`2</a>);
```

The VirtualFileBaseCollection type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_VirtualFileBaseCollection__ctor">VirtualFileBaseCollection()</a></td><td>
Initializes a new instance of the VirtualFileBaseCollection class that uses a case-insensitive comparer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_VirtualFileBaseCollection__ctor_1">VirtualFileBaseCollection(IEqualityComparer(String))</a></td><td>
Initializes a new instance of the VirtualFileBaseCollection class that uses the specified equality comparer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Hosting_VirtualFileBaseCollection__ctor_2">VirtualFileBaseCollection(IEqualityComparer(String), Int32)</a></td><td>
Initializes a new instance of the VirtualFileBaseCollection class that uses the specified equality comparer.</td></tr></table>&nbsp;
<a href="#virtualfilebasecollection-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132467" target="_blank">Comparer</a></td><td>
Gets the generic equality comparer that is used to determine equality of keys in the collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132433" target="_blank">Count</a></td><td>
Gets the number of elements actually contained in the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132468" target="_blank">Dictionary</a></td><td>
Gets the lookup dictionary of the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132470" target="_blank">Item(TKey)</a></td><td>
Gets the element with the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132434" target="_blank">Item(Int32)</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132435" target="_blank">Items</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> wrapper around the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr></table>&nbsp;
<a href="#virtualfilebasecollection-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132404" target="_blank">Add</a></td><td>
Adds an object to the end of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132449" target="_blank">ChangeItemKey</a></td><td>
Changes the key associated with the specified element in the lookup dictionary.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132405" target="_blank">Clear</a></td><td>
Removes all elements from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132450" target="_blank">ClearItems</a></td><td>
Removes all elements from the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132452" target="_blank">Contains(TKey)</a></td><td>
Determines whether the collection contains an element with the specified key.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132407" target="_blank">Contains(T)</a></td><td>
Determines whether an element is in the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132408" target="_blank">CopyTo</a></td><td>
Copies the entire <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> to a compatible one-dimensional <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at the specified index of the target array.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132409" target="_blank">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Web_Hosting_VirtualFileBaseCollection_GetKeyForItem">GetKeyForItem</a></td><td>
Extracts the key from the specified element.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/ms132454" target="_blank">KeyedCollection(TKey, TItem).GetKeyForItem(TItem)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132410" target="_blank">IndexOf</a></td><td>
Searches for the specified object and returns the zero-based index of the first occurrence within the entire <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132411" target="_blank">Insert</a></td><td>
Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a> at the specified index.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132456" target="_blank">InsertItem</a></td><td>
Inserts an element into the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a> at the specified index.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132459" target="_blank">Remove(TKey)</a></td><td>
Removes the element with the specified key from the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132413" target="_blank">Remove(T)</a></td><td>
Removes the first occurrence of a specific object from the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132414" target="_blank">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection</a>(<a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132461" target="_blank">RemoveItem</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection(TKey, TItem)</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms132463" target="_blank">SetItem</a></td><td>
Replaces the item at the specified index with the specified item.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ms132438" target="_blank">KeyedCollection</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">VirtualFileBase</a>).)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#virtualfilebasecollection-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#virtualfilebasecollection-class">Back to Top</a>

## Remarks

The default constructor for this collection does a culture-invariant case-insensitive comparison on the keys. This allows for proper case-insensitive web-oriented behavior that is generally expected.


## See Also


#### Reference
<a href="N_GSF_Web_Hosting">GSF.Web.Hosting Namespace</a><br /><a href="http://msdn2.microsoft.com/en-us/library/a45484hf" target="_blank">System.Web.Hosting.VirtualFileBase</a><br />