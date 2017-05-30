# GSF.Scheduling Namespace
 

Contains classes used to schedule operations using standard UNIX crontab syntax.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Scheduling_Schedule">Schedule</a></td><td>
Represents a schedule defined using UNIX crontab syntax.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_Scheduling_ScheduleManager">ScheduleManager</a></td><td>
Monitors multiple <a href="T_GSF_Scheduling_Schedule">Schedule</a> at an interval of one minute to check if they are due.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a></td><td>
Represents a part of the <a href="T_GSF_Scheduling_Schedule">Schedule</a>.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a></td><td>
Indicates the date/time element that a <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_Scheduling_SchedulePartTextSyntax">SchedulePartTextSyntax</a></td><td>
Indicates the syntax used in a <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> for specifying its values.</td></tr></table>&nbsp;
