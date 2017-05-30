# Schedule Class
 

Represents a schedule defined using UNIX crontab syntax.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Scheduling.Schedule<br />
**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class Schedule
```

**VB**<br />
``` VB
Public Class Schedule
```

**C++**<br />
``` C++
public ref class Schedule
```

**F#**<br />
``` F#
type Schedule =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Scheduling.Schedule = function();

Type.createClass(
	'GSF.Scheduling.Schedule');
```

The Schedule type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule__ctor">Schedule()</a></td><td>
Initializes a new instance of the Schedule class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule__ctor_1">Schedule(String)</a></td><td>
Initializes a new instance of the Schedule class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule__ctor_2">Schedule(String, String)</a></td><td>
Initializes a new instance of the Schedule class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule__ctor_3">Schedule(String, String, String)</a></td><td>
Initializes a new instance of the Schedule class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule__ctor_4">Schedule(String, String, String, Boolean)</a></td><td>
Initializes a new instance of the Schedule class.</td></tr></table>&nbsp;
<a href="#schedule-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_DayPart">DayPart</a></td><td>
Gets the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> of the Schedule that represents day of month <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_DaysOfWeekPart">DaysOfWeekPart</a></td><td>
Gets the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> of the Schedule that represents day of week <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_Description">Description</a></td><td>
Gets or sets a description of the Schedule.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_HourPart">HourPart</a></td><td>
Gets the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> of the Schedule that represents hour <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_LastDueAt">LastDueAt</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a> when the Schedule was last due.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_MinutePart">MinutePart</a></td><td>
Gets the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> of the Schedule that represents minute <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_MonthPart">MonthPart</a></td><td>
Gets the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> of the Schedule that represents month <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_Name">Name</a></td><td>
Gets or sets the name of the Schedule.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_Rule">Rule</a></td><td>
Gets or sets the rule of the Schedule defined in UNIX crontab syntax.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_Status">Status</a></td><td>
Gets the current status of the Schedule.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Scheduling_Schedule_UseLocalTime">UseLocalTime</a></td><td>
Gets or sets a flag that determines whether the scheduler uses local time or UTC time for scheduling.</td></tr></table>&nbsp;
<a href="#schedule-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule_Equals">Equals</a></td><td>
Determines whether the specified Schedule is equal to the current Schedule.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule_GetHashCode">GetHashCode</a></td><td>
Gets a hash code for the Schedule.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule_IsDue">IsDue</a></td><td>
Checks whether the Schedule is due at the present system time.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Scheduling_Schedule_ToString">ToString</a></td><td>
Gets the string representation of Schedule.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">Object.ToString()</a>.)</td></tr></table>&nbsp;
<a href="#schedule-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#schedule-class">Back to Top</a>

## Remarks

Operators:

There are several ways of specifying multiple date/time values in a field:
&nbsp;<ul><li>The comma (',') operator specifies a list of values, for example: "1,3,4,7,8"</li><li>The dash ('-') operator specifies a range of values, for example: "1-6", which is equivalent to "1,2,3,4,5,6"</li><li>The asterisk ('*') operator specifies all possible values for a field. For example, an asterisk in the hour time field would be equivalent to 'every hour' (subject to matching other specified fields).</li><li>The slash ('/') operator (called "step"), which can be used to skip a given number of values. For example, "*/3" in the hour time field is equivalent to "0,3,6,9,12,15,18,21". So "*" specifies 'every hour' but the "*/3" means only those hours divisible by 3.</li></ul>&nbsp;
Fields:


```
+---------------- minute (0 - 59)
|  +------------- hour (0 - 23)
|  |  +---------- day of month (1 - 31)
|  |  |  +------- month (1 - 12)
|  |  |  |  +---- day of week (0 - 7) (Sunday=0 or 7)
|  |  |  |  |
*  *  *  *  *
```


Each of the patterns from the first five fields may be either * (an asterisk), which matches all legal values, or a list of elements separated by commas.

See <a href="http://en.wikipedia.org/wiki/Cron" target="_blank">http://en.wikipedia.org/wiki/Cron</a> for more information.


## See Also


#### Reference
<a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br /><a href="T_GSF_Scheduling_SchedulePart">GSF.Scheduling.SchedulePart</a><br /><a href="T_GSF_Scheduling_ScheduleManager">GSF.Scheduling.ScheduleManager</a><br />