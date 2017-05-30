# ChannelDefinition Class
 

Represents a channel definition in a PQDIF file. The channel definition resides within a <a href="T_GSF_PQDIF_Logical_DataSourceRecord">DataSourceRecord</a> and defines a <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.ChannelDefinition<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class ChannelDefinition : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ChannelDefinition>
```

**VB**<br />
``` VB
Public Class ChannelDefinition
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of ChannelDefinition)
```

**C++**<br />
``` C++
public ref class ChannelDefinition : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ChannelDefinition^>
```

**F#**<br />
``` F#
type ChannelDefinition =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><ChannelDefinition>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.ChannelDefinition = function();

Type.createClass(
	'GSF.PQDIF.Logical.ChannelDefinition',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The ChannelDefinition type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelDefinition__ctor">ChannelDefinition</a></td><td>
Creates a new instance of the ChannelDefinition class.</td></tr></table>&nbsp;
<a href="#channeldefinition-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_ChannelName">ChannelName</a></td><td>
Gets a string identifier for the channel definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_DataSource">DataSource</a></td><td>
Gets the data source record in which the channel definition resides.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_Phase">Phase</a></td><td>
Gets the phase measured by the device.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_PhysicalStructure">PhysicalStructure</a></td><td>
Gets the physical structure of the channel definition.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_QuantityMeasured">QuantityMeasured</a></td><td>
Gets the physical quantity under measurement (Voltage, Current Power, etc).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_QuantityName">QuantityName</a></td><td>
Gets the name of the quantity.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_QuantityTypeID">QuantityTypeID</a></td><td>
Gets the quantity type ID, which specifies how the data inside instances of this definition should be interpreted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_ChannelDefinition_SeriesDefinitions">SeriesDefinitions</a></td><td>
Gets the series definitions defined in this channel definition.</td></tr></table>&nbsp;
<a href="#channeldefinition-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelDefinition_AddNewSeriesDefinition">AddNewSeriesDefinition</a></td><td>
Adds a new series definition to the collection of series definitions in this channel definition.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelDefinition_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> is equal to the current ChannelDefinition.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelDefinition_Equals">Equals(ChannelDefinition)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelDefinition_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_ChannelDefinition_Remove">Remove</a></td><td>
Removes the given series definition from the collection of series definitions.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#channeldefinition-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_ChannelDefinitionIndexTag">ChannelDefinitionIndexTag</a></td><td>
Tag that identifies the channel definition index.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_ChannelNameTag">ChannelNameTag</a></td><td>
Tag that identifies the channel name.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_OneSeriesDefinitionTag">OneSeriesDefinitionTag</a></td><td>
Tag that identifies a single series definition within the collection.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_PhaseIDTag">PhaseIDTag</a></td><td>
Tag that identifies the phase ID.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_QuantityMeasuredIDTag">QuantityMeasuredIDTag</a></td><td>
Tag that identifies the quantity measured ID.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_QuantityNameTag">QuantityNameTag</a></td><td>
Tag that identifies the quantity name.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_QuantityTypeIDTag">QuantityTypeIDTag</a></td><td>
Tag that identifies the quantity type.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_ChannelDefinition_SeriesDefinitionsTag">SeriesDefinitionsTag</a></td><td>
Tag that identifies the series definitions collection.</td></tr></table>&nbsp;
<a href="#channeldefinition-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#channeldefinition-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />