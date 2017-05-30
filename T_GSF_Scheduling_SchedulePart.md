# SchedulePart Class
 

Represents a part of the <a href="T_GSF_Scheduling_Schedule">Schedule</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Scheduling.SchedulePart<br />
**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class SchedulePart
```

**VB**<br />
``` VB
Public Class SchedulePart
```

**C++**<br />
``` C++
public ref class SchedulePart
```

**F#**<br />
``` F#
type SchedulePart =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Scheduling.SchedulePart = function();

Type.createClass(
	'GSF.Scheduling.SchedulePart');
```

The SchedulePart type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_SchedulePart__ctor">SchedulePart</a></td><td>
Initializes a new instance of the SchedulePart class.</td></tr></table>&nbsp;
<a href="#schedulepart-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_SchedulePart_DateTimePart">DateTimePart</a></td><td>
Gets the <a href="P_GSF_Scheduling_SchedulePart_DateTimePart">DateTimePart</a> that the SchedulePart object represents.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_SchedulePart_Description">Description</a></td><td>
Gets a meaningful description of the SchedulePart object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_SchedulePart_Values">Values</a></td><td>
Gets the list of values for the SchedulePart object specified using <a href="P_GSF_Scheduling_SchedulePart_ValueText">ValueText</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_SchedulePart_ValueText">ValueText</a></td><td>
Gets the text used to specify the values for the SchedulePart object.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_SchedulePart_ValueTextSyntax">ValueTextSyntax</a></td><td>
Gets the <a href="T_GSF_Scheduling_SchedulePartTextSyntax">SchedulePartTextSyntax</a> used in the <a href="P_GSF_Scheduling_SchedulePart_ValueText">ValueText</a> for specifying the values of the SchedulePart object.</td></tr></table>&nbsp;
<a href="#schedulepart-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_SchedulePart_Matches">Matches</a></td><td>
Determines if the <a href="P_GSF_Scheduling_SchedulePart_Values">Values</a> for the <a href="P_GSF_Scheduling_SchedulePart_DateTimePart">DateTimePart</a> that the SchedulePart object represents matches the specified *dateTime*.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#schedulepart-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#schedulepart-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br /><a href="T_GSF_Scheduling_Schedule">GSF.Scheduling.Schedule</a><br />