# DateTimeExtensions Class
 

Defines extension functions related to Date/Time manipulation.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.DateTimeExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class DateTimeExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class DateTimeExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class DateTimeExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type DateTimeExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.DateTimeExtensions = function();

Type.createClass(
	'GSF.DateTimeExtensions');
```

The DateTimeExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_AbbreviatedMonthName">AbbreviatedMonthName</a></td><td>
Gets the abbreviated month name for month of the timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_AbbreviatedWeekdayName">AbbreviatedWeekdayName</a></td><td>
Gets the abbreviated weekday name for weekday of the timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_BaselinedTimestamp">BaselinedTimestamp</a></td><td>
Creates a baselined timestamp which begins at the specified time interval.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_DistanceBeyondSecond">DistanceBeyondSecond</a></td><td>
Gets the distance, in <a href="T_GSF_Ticks">Ticks</a>, beyond the top of the *timestamp* second.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeIsValid">LocalTimeIsValid</a></td><td>
Determines if the specified local time is valid, by comparing it to the system clock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeTo">LocalTimeTo(DateTime, String)</a></td><td>
Converts given local time to time in specified time zone.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeTo_1">LocalTimeTo(DateTime, TimeZoneInfo)</a></td><td>
Converts given local time to time in specified time zone.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeToCentralTime">LocalTimeToCentralTime</a></td><td>
Converts given local time to Central time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeToEasternTime">LocalTimeToEasternTime</a></td><td>
Converts given local time to Eastern time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeToMountainTime">LocalTimeToMountainTime</a></td><td>
Converts given local time to Mountain time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeToPacificTime">LocalTimeToPacificTime</a></td><td>
Converts given local time to Pacific time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_LocalTimeToUniversalTime">LocalTimeToUniversalTime</a></td><td>
Converts given local time to Universally Coordinated Time (a.k.a., Greenwich Meridian Time).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_MonthName">MonthName</a></td><td>
Gets the full month name for month of the timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_ShortWeekdayName">ShortWeekdayName</a></td><td>
Gets the shortest weekday name for weekday of the timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_TimeIsValid">TimeIsValid</a></td><td>
Determines if time is valid, by comparing it to the specified current time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_TimeZoneToTimeZone">TimeZoneToTimeZone(DateTime, String, String)</a></td><td>
Converts given timestamp from one time zone to another using standard names for time zones.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_TimeZoneToTimeZone_1">TimeZoneToTimeZone(DateTime, TimeZoneInfo, TimeZoneInfo)</a></td><td>
Converts given timestamp from one time zone to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UniversalTimeTo">UniversalTimeTo(DateTime, String)</a></td><td>
Converts the specified Universally Coordinated Time timestamp to timestamp in specified time zone.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UniversalTimeTo_1">UniversalTimeTo(DateTime, TimeZoneInfo)</a></td><td>
Converts the specified Universally Coordinated Time timestamp to timestamp in specified time zone.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UniversalTimeToCentralTime">UniversalTimeToCentralTime</a></td><td>
Converts the specified Universally Coordinated Time timestamp to Central time timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UniversalTimeToEasternTime">UniversalTimeToEasternTime</a></td><td>
Converts the specified Universally Coordinated Time timestamp to Eastern time timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UniversalTimeToMountainTime">UniversalTimeToMountainTime</a></td><td>
Converts the specified Universally Coordinated Time timestamp to Mountain time timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UniversalTimeToPacificTime">UniversalTimeToPacificTime</a></td><td>
Converts the specified Universally Coordinated Time timestamp to Pacific time timestamp.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_UtcTimeIsValid">UtcTimeIsValid</a></td><td>
Determines if the specified UTC time is valid, by comparing it to the system clock.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_DateTimeExtensions_WeekdayName">WeekdayName</a></td><td>
Gets the full weekday name for weekday of the timestamp.</td></tr></table>&nbsp;
<a href="#datetimeextensions-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF">GSF Namespace</a><br />