# SeriesDefinition Class
 

Definition of a <a href="T_GSF_PQDIF_Logical_SeriesInstance">SeriesInstance</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.SeriesDefinition<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SeriesDefinition : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SeriesDefinition>
```

**VB**<br />
``` VB
Public Class SeriesDefinition
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of SeriesDefinition)
```

**C++**<br />
``` C++
public ref class SeriesDefinition : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SeriesDefinition^>
```

**F#**<br />
``` F#
type SeriesDefinition =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SeriesDefinition>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.SeriesDefinition = function();

Type.createClass(
	'GSF.PQDIF.Logical.SeriesDefinition',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The SeriesDefinition type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesDefinition__ctor">SeriesDefinition</a></td><td>
Creates a new instance of the SeriesDefinition class.</td></tr></table>&nbsp;
<a href="#seriesdefinition-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_ChannelDefinition">ChannelDefinition</a></td><td>
Gets the channel definition in which the series definition resides.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_PhysicalStructure">PhysicalStructure</a></td><td>
Gets the physical structure of the series definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_QuantityCharacteristicID">QuantityCharacteristicID</a></td><td>
Gets additional detail about the meaning of the series data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_QuantityUnits">QuantityUnits</a></td><td>
Gets the units of the data in the series.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_SeriesNominalQuantity">SeriesNominalQuantity</a></td><td>
Gets the nominal quantity of the series.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_StorageMethodID">StorageMethodID</a></td><td>
Gets the storage method ID, which can be used with <a href="T_GSF_PQDIF_Logical_StorageMethods">StorageMethods</a> to determine how the data is stored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_ValueTypeID">ValueTypeID</a></td><td>
Gets the value type ID of the series.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesDefinition_ValueTypeName">ValueTypeName</a></td><td>
Gets the value type name of the series.</td></tr></table>&nbsp;
<a href="#seriesdefinition-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesDefinition_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesDefinition_Equals">Equals(SeriesDefinition)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesDefinition_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesDefinition_HasElement">HasElement</a></td><td>
Determines whether an element identified by the given tag exists in this object's physical structure.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#seriesdefinition-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesDefinition_QuantityCharacteristicIDTag">QuantityCharacteristicIDTag</a></td><td>
Tag that identifies the characteristic ID of the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesDefinition_QuantityUnitsIDTag">QuantityUnitsIDTag</a></td><td>
Tag that identifies the quantity units ID of the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesDefinition_SeriesNominalQuantityTag">SeriesNominalQuantityTag</a></td><td>
Tag that identifies the nominal quantity of the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesDefinition_StorageMethodIDTag">StorageMethodIDTag</a></td><td>
Tag that identifies the storage method ID of the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesDefinition_ValueTypeIDTag">ValueTypeIDTag</a></td><td>
Tag that identifies the value type ID of the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesDefinition_ValueTypeNameTag">ValueTypeNameTag</a></td><td>
Tag that identifies the value type name of the series.</td></tr></table>&nbsp;
<a href="#seriesdefinition-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#seriesdefinition-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />