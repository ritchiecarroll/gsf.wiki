# Outage Class
 

Represents an outage as a start time and an end time.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_Range_1">GSF.Range</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)<br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.IO.Outage<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Outage : <a href="T_GSF_Range_1">Range</a><<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Outage>
```

**VB**<br />
``` VB
Public Class Outage
	Inherits <a href="T_GSF_Range_1">Range</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>)
	Implements <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a>(Of Outage)
```

**C++**<br />
``` C++
public ref class Outage : public <a href="T_GSF_Range_1">Range</a><<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Outage^>
```

**F#**<br />
``` F#
type Outage =  
    class
        inherit <a href="T_GSF_Range_1">Range</a><<a href="http://msdn2.microsoft.com/en-us/library/bb341783" target="_blank">DateTimeOffset</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable</a><Outage>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.Outage = function();

Type.createClass(
	'GSF.IO.Outage',
	<a href="T_GSF_Range_1">GSF.Range`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ms131187" target="_blank">IEquatable`1</a>);
```

The Outage type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Outage__ctor">Outage(Range(DateTimeOffset))</a></td><td>
Creates a new Outage with the same start and end time as the given range.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Outage__ctor_1">Outage(DateTimeOffset, DateTimeOffset)</a></td><td>
Creates a new Outage with the specified start and end time.</td></tr></table>&nbsp;
<a href="#outage-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Range_1_End">End</a></td><td>
Gets the end value of the range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Range_1_Start">Start</a></td><td>
Gets the start value of the range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr></table>&nbsp;
<a href="#outage-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_3">Contains(T)</a></td><td>
Determines whether the range contains the given value.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains">Contains(Range(T))</a></td><td>
Determines whether the range contains the given range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_4">Contains(T, IComparer(T))</a></td><td>
Determines whether the range contains the given value.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_5">Contains(T, Comparison(T))</a></td><td>
Determines whether the range contains the given value.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_1">Contains(Range(T), IComparer(T))</a></td><td>
Determines whether the range contains the given range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Contains_2">Contains(Range(T), Comparison(T))</a></td><td>
Determines whether the range contains the given range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Outage_Equals_1">Equals(Object)</a></td><td>
Determines if this Outage equals another object.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Outage_Equals">Equals(Outage)</a></td><td>
Determines if this Outage equals another outage.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_Outage_GetHashCode">GetHashCode</a></td><td>
Gets the hash code for this Outage.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Merge">Merge(Range(T))</a></td><td>
Merges two ranges into one range that fully encompasses both ranges.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Merge_1">Merge(Range(T), IComparer(T))</a></td><td>
Merges two ranges into one range that fully encompasses both ranges.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Merge_2">Merge(Range(T), Comparison(T))</a></td><td>
Merges two ranges into one range that fully encompasses both ranges.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_Outage_MergeOverlapping">MergeOverlapping</a></td><td>
Merges all consecutive groups of overlapping ranges in a collection and returns the resulting collection of outages.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Overlaps">Overlaps(Range(T))</a></td><td>
Determines whether the range overlaps with the given range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Overlaps_1">Overlaps(Range(T), IComparer(T))</a></td><td>
Determines whether the range overlaps with the given range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Range_1_Overlaps_2">Overlaps(Range(T), Comparison(T))</a></td><td>
Determines whether the range overlaps with the given range.
 (Inherited from <a href="T_GSF_Range_1">Range(T)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#outage-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#outage-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />