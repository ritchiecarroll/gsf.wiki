# SeriesInstance Class
 

Represents an instance of a series in a PQDIF file. A series instance resides in a <a href="T_GSF_PQDIF_Logical_ChannelInstance">ChannelInstance</a> and is defined by a <a href="T_GSF_PQDIF_Logical_SeriesDefinition">SeriesDefinition</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.SeriesInstance<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SeriesInstance : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SeriesInstance>
```

**VB**<br />
``` VB
Public Class SeriesInstance
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of SeriesInstance)
```

**C++**<br />
``` C++
public ref class SeriesInstance : <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SeriesInstance^>
```

**F#**<br />
``` F#
type SeriesInstance =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><SeriesInstance>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.SeriesInstance = function();

Type.createClass(
	'GSF.PQDIF.Logical.SeriesInstance',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The SeriesInstance type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesInstance__ctor">SeriesInstance</a></td><td>
Creates a new instance of the SeriesInstance class.</td></tr></table>&nbsp;
<a href="#seriesinstance-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_Channel">Channel</a></td><td>
Gets the channel instance in which the series instance resides.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_Definition">Definition</a></td><td>
Gets the series definition that defines the series.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_OriginalValues">OriginalValues</a></td><td>
Gets the original data values, after expanding sequences and scale and offset modifications.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_PhysicalStructure">PhysicalStructure</a></td><td>
Gets the physical structure of the series instance.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesOffset">SeriesOffset</a></td><td>
Gets the value added to the values in order to restore the original data values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesScale">SeriesScale</a></td><td>
Gets the value by which to scale the values in order to restore the original data values.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesShareChannel">SeriesShareChannel</a></td><td>
Gets the channel that owns the series to be shared.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesShareChannelIndex">SeriesShareChannelIndex</a></td><td>
Gets the index of the channel that owns the series to be shared.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesShareSeries">SeriesShareSeries</a></td><td>
Gets the series to be shared.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesShareSeriesIndex">SeriesShareSeriesIndex</a></td><td>
Gets the index of the series to be shared.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesValues">SeriesValues</a></td><td>
Gets the values contained in this series instance.</td></tr></table>&nbsp;
<a href="#seriesinstance-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesInstance_Equals_1">Equals(Object)</a></td><td>
Determines whether the specified SeriesInstance is equal to the current SeriesInstance.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesInstance_Equals">Equals(SeriesInstance)</a></td><td>
Indicates whether the current object is equal to another object of the same type.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesInstance_GetHashCode">GetHashCode</a></td><td>
Serves as a hash function for a particular type.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesInstance_SetValues">SetValues(IList(Object))</a></td><td>
Sets the raw values to be written to the PQDIF file as the <a href="P_GSF_PQDIF_Logical_SeriesInstance_SeriesValues">SeriesValues</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PQDIF_Logical_SeriesInstance_SetValues_1">SetValues(Object, Object, Object)</a></td><td>
Sets the values to be written to the PQDIF file for the increment storage method.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#seriesinstance-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesInstance_SeriesOffsetTag">SeriesOffsetTag</a></td><td>
Tag that identifies the offset value to apply to the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesInstance_SeriesScaleTag">SeriesScaleTag</a></td><td>
Tag that identifies the scale value to apply to the series.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesInstance_SeriesShareChannelIndexTag">SeriesShareChannelIndexTag</a></td><td>
Tag that identifies the index of the channel that owns the series to be shared.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesInstance_SeriesShareSeriesIndexTag">SeriesShareSeriesIndexTag</a></td><td>
Tag that identifies the index of the series to be shared.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_SeriesInstance_SeriesValuesTag">SeriesValuesTag</a></td><td>
Tag that identifies the values contained in the series.</td></tr></table>&nbsp;
<a href="#seriesinstance-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#seriesinstance-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />