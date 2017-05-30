# DateTimePart Enumeration
 

Indicates the date/time element that a <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum DateTimePart
```

**VB**<br />
``` VB
Public Enumeration DateTimePart
```

**C++**<br />
``` C++
public enum class DateTimePart
```

**F#**<br />
``` F#
type DateTimePart
```

**JavaScript**<br />
``` JavaScript
GSF.Scheduling.DateTimePart = function();
GSF.Scheduling.DateTimePart.createEnum('GSF.Scheduling.DateTimePart', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Scheduling.DateTimePart.Minute">**Minute**</td><td>0</td><td><a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents minutes. Legal values are 0 through 59.</td></tr><tr><td /><td target="F:GSF.Scheduling.DateTimePart.Hour">**Hour**</td><td>1</td><td><a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents hours. Legal values are 0 through 23.</td></tr><tr><td /><td target="F:GSF.Scheduling.DateTimePart.Day">**Day**</td><td>2</td><td><a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents day of month. Legal values are 1 through 31.</td></tr><tr><td /><td target="F:GSF.Scheduling.DateTimePart.Month">**Month**</td><td>3</td><td><a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents months. Legal values are 1 through 12.</td></tr><tr><td /><td target="F:GSF.Scheduling.DateTimePart.DayOfWeek">**DayOfWeek**</td><td>4</td><td><a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents day of week. Legal values are 0 through 7 where 0 is Sunday.</td></tr></table>

## Remarks
This enumeration specifically corresponds to the UNIX crontab date/time elements.

## See Also


#### Reference
<a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />