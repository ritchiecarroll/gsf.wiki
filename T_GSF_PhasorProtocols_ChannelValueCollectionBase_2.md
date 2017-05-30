# ChannelValueCollectionBase(*TDefinition*, *TValue*) Class
 

Represents a protocol independent collection of <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> objects.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">System.Collections.ObjectModel.Collection</a>(*TValue*)<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Collections_ListCollection_1">GSF.Collections.ListCollection</a>(*TValue*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">GSF.PhasorProtocols.ChannelCollectionBase</a>(*TValue*)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.ChannelValueCollectionBase(TDefinition, TValue)<br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_AnalogValueCollection">GSF.PhasorProtocols.AnalogValueCollection</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_DigitalValueCollection">GSF.PhasorProtocols.DigitalValueCollection</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_FrequencyValueCollection">GSF.PhasorProtocols.FrequencyValueCollection</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_PhasorProtocols_PhasorValueCollection">GSF.PhasorProtocols.PhasorValueCollection</a><br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
public abstract class ChannelValueCollectionBase<TDefinition, TValue> : <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase</a><TValue>
where TDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
where TValue : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><TDefinition>

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>
Public MustInherit Class ChannelValueCollectionBase(Of TDefinition As <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>, TValue As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a>(Of TDefinition)})
	Inherits <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase</a>(Of TValue)
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>]
generic<typename TDefinition, typename TValue>
where TDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a>
where TValue : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><TDefinition>
public ref class ChannelValueCollectionBase abstract : public <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase</a><TValue>
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bcfsa90a" target="_blank">SerializableAttribute</a>>]
type ChannelValueCollectionBase<'TDefinition, 'TValue when 'TDefinition : <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> when 'TValue : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue</a><'TDefinition>> =  
    class
        inherit <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase</a><'TValue>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>TDefinition</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelDefinition">IChannelDefinition</a> type that the <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> references.</dd><dt>TValue</dt><dd>Specific <a href="T_GSF_PhasorProtocols_IChannelValue_1">IChannelValue(T)</a> type that the ChannelValueCollectionBase(TDefinition, TValue) contains.</dd></dl>&nbsp;
The ChannelValueCollectionBase(TDefinition, TValue) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2__ctor">ChannelValueCollectionBase(TDefinition, TValue)(Int32)</a></td><td>
Creates a new ChannelValueCollectionBase(TDefinition, TValue) using specified *lastValidIndex*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2__ctor_1">ChannelValueCollectionBase(TDefinition, TValue)(SerializationInfo, StreamingContext)</a></td><td>
Creates a new ChannelValueCollectionBase(TDefinition, TValue) from serialization parameters.</td></tr></table>&nbsp;
<a href="#channelvaluecollectionbase(*tdefinition*,-*tvalue*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueCollectionBase_2_AllValuesAssigned">AllValuesAssigned</a></td><td>
Gets a boolean value indicating if all of the composite values have been assigned a value.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueCollectionBase_2_Attributes">Attributes</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary(TKey, TValue)</a> of string based property names and values for this ChannelValueCollectionBase(TDefinition, TValue) object.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelCollectionBase_1_Attributes">ChannelCollectionBase(T).Attributes</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelValueCollectionBase_2_BinaryLength">BinaryLength</a></td><td>
Gets the length of the <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.
 (Overrides <a href="P_GSF_PhasorProtocols_ChannelCollectionBase_1_BinaryLength">ChannelCollectionBase(T).BinaryLength</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ListCollection_1_Count">Count</a></td><td>
Gets the number of elements contained in the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Collections_ListCollection_1_Item">Item</a></td><td>
Gets or sets the element at the specified index.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Collections_ListCollection_1_Items">Items</a></td><td>
Gets a <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> wrapper around the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCollectionBase_1_MaximumCount">MaximumCount</a></td><td>
Gets or sets the maximum allowed number of items for this <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCollectionBase_1_State">State</a></td><td>
Gets or sets the parsing state for this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PhasorProtocols_ChannelCollectionBase_1_Tag">Tag</a></td><td>
Gets or sets a user definable reference to an object associated with this <a href="T_GSF_PhasorProtocols_IChannel">IChannel</a> object.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#channelvaluecollectionbase(*tdefinition*,-*tvalue*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Add">Add</a></td><td>
Adds an item to the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_AddRange">AddRange</a></td><td>
Adds the elements of the specified collection to the end of the <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Clear">Clear</a></td><td>
Removes all items from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2_ClearItems">ClearItems</a></td><td>
Removes all elements from the ChannelValueCollectionBase(TDefinition, TValue).
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_ClearItems">ChannelCollectionBase(T).ClearItems()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Contains">Contains</a></td><td>
Determines whether the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> contains a specific value.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_CopyTo">CopyTo</a></td><td>
Copies the elements of the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a> to an <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a>, starting at a particular <a href="http://msdn2.microsoft.com/en-us/library/czz5hkty" target="_blank">Array</a> index.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_GenerateBinaryImage">GenerateBinaryImage</a></td><td>
Generates binary image of the object and copies it into the given buffer, for <a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">BinaryLength</a> bytes.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2_GetObjectData">GetObjectData</a></td><td>
Populates a <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> with the data needed to serialize the target object.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_GetObjectData">ChannelCollectionBase(T).GetObjectData(SerializationInfo, StreamingContext)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_IndexOf">IndexOf</a></td><td>
Determines the index of a specific item in the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Insert">Insert</a></td><td>
Inserts an item to the <a href="http://msdn2.microsoft.com/en-us/library/5y536ey6" target="_blank">IList(T)</a> at the specified index.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2_InsertItem">InsertItem</a></td><td>
Inserts an element into the ChannelValueCollectionBase(TDefinition, TValue) at the specified index.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_InsertItem">ChannelCollectionBase(T).InsertItem(Int32, T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_OnCollectionChanged">OnCollectionChanged</a></td><td>
Raises the <a href="http://msdn2.microsoft.com/en-us/library/ms628284" target="_blank">NotifyCollectionChangedEventHandler</a> event.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_RefreshBinding">RefreshBinding</a></td><td>
Manually sends a <a href="http://msdn2.microsoft.com/en-us/library/ms668632" target="_blank">Reset</a> to the collection changed event.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_Remove">Remove</a></td><td>
Removes the first occurrence of a specific object from the <a href="http://msdn2.microsoft.com/en-us/library/92t2ye13" target="_blank">ICollection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Collections_ListCollection_1_RemoveAt">RemoveAt</a></td><td>
Removes the element at the specified index of the <a href="http://msdn2.microsoft.com/en-us/library/ms132397" target="_blank">Collection(T)</a>.
 (Inherited from <a href="T_GSF_Collections_ListCollection_1">ListCollection(T)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2_RemoveItem">RemoveItem</a></td><td>
Removes the element at the specified index of the ChannelValueCollectionBase(TDefinition, TValue).
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_RemoveItem">ChannelCollectionBase(T).RemoveItem(Int32)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_ChannelValueCollectionBase_2_SetItem">SetItem</a></td><td>
Replaces the element at the specified index.
 (Overrides <a href="M_GSF_PhasorProtocols_ChannelCollectionBase_1_SetItem">ChannelCollectionBase(T).SetItem(Int32, T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#channelvaluecollectionbase(*tdefinition*,-*tvalue*)-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_PhasorProtocols_ChannelCollectionBase_1_CollectionChanged">CollectionChanged</a></td><td>
Notifies listeners of dynamic changes, such as when items get added and removed or the whole list is refreshed.
 (Inherited from <a href="T_GSF_PhasorProtocols_ChannelCollectionBase_1">ChannelCollectionBase(T)</a>.)</td></tr></table>&nbsp;
<a href="#channelvaluecollectionbase(*tdefinition*,-*tvalue*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#channelvaluecollectionbase(*tdefinition*,-*tvalue*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />