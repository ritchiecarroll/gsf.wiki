# SchedulePartTextSyntax Enumeration
 

Indicates the syntax used in a <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> for specifying its values.

**Namespace:**&nbsp;<a href="N_GSF_Scheduling">GSF.Scheduling</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum SchedulePartTextSyntax
```

**VB**<br />
``` VB
Public Enumeration SchedulePartTextSyntax
```

**C++**<br />
``` C++
public enum class SchedulePartTextSyntax
```

**F#**<br />
``` F#
type SchedulePartTextSyntax
```

**JavaScript**<br />
``` JavaScript
GSF.Scheduling.SchedulePartTextSyntax = function();
GSF.Scheduling.SchedulePartTextSyntax.createEnum('GSF.Scheduling.SchedulePartTextSyntax', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.Scheduling.SchedulePartTextSyntax.Any">**Any**</td><td>0</td><td>Values for the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> were specified using the '*' text syntax. Included values are all legal values for the <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a> that the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents.</td></tr><tr><td /><td target="F:GSF.Scheduling.SchedulePartTextSyntax.EveryN">**EveryN**</td><td>1</td><td>Values for the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> were specified using the '*/n' text syntax. Included values are legal values for the <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a> that the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents that are divisible by 'n'.</td></tr><tr><td /><td target="F:GSF.Scheduling.SchedulePartTextSyntax.Range">**Range**</td><td>2</td><td>Values for the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> were specified using the 'n1-nn' text syntax. Included values are legal values for the <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a> that the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents that are within the specified range.</td></tr><tr><td /><td target="F:GSF.Scheduling.SchedulePartTextSyntax.Specific">**Specific**</td><td>3</td><td>Values for the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> were specified using the 'n1,n2,nn' text syntax. Included values are specific legal values for the <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a> that the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents.</td></tr><tr><td /><td target="F:GSF.Scheduling.SchedulePartTextSyntax.RangeWithEveryN">**RangeWithEveryN**</td><td>4</td><td>Values for the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> were specified using the 'n1-nn/n' text syntax. Included values are legal values for the <a href="T_GSF_Scheduling_DateTimePart">DateTimePart</a> that the <a href="T_GSF_Scheduling_SchedulePart">SchedulePart</a> represents that are within the specified range and that are divisible by 'n'.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_Scheduling">GSF.Scheduling Namespace</a><br />