# AlarmSeverity Enumeration
 

Represents the severity of alarms.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum AlarmSeverity
```

**VB**<br />
``` VB
Public Enumeration AlarmSeverity
```

**C++**<br />
``` C++
public enum class AlarmSeverity
```

**F#**<br />
``` F#
type AlarmSeverity
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.AlarmSeverity = function();
GSF.TimeSeries.AlarmSeverity.createEnum('GSF.TimeSeries.AlarmSeverity', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.None">**None**</td><td>0</td><td>Indicates that an alarm is of no importance.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Information">**Information**</td><td>50</td><td>Indicates that an alarm is informative, but not dangerous.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Low">**Low**</td><td>150</td><td>Indicates that an alarm is not very important.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.MediumLow">**MediumLow**</td><td>300</td><td>Indicates that an alarm is somewhat important.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Medium">**Medium**</td><td>500</td><td>Indicates that an alarm is moderately importance.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.MediumHigh">**MediumHigh**</td><td>700</td><td>Indicates that an alarm is important.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.High">**High**</td><td>850</td><td>Indicates that an alarm is very important.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Unreasonable">**Unreasonable**</td><td>900</td><td>Indicates an alarm for a value that is unreasonable.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Critical">**Critical**</td><td>950</td><td>Indicates than an alarm signifies a dangerous situation.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Latched">**Latched**</td><td>980</td><td>Indicates an alarm for a value that is latched, i.e., flat-lined.</td></tr><tr><td /><td target="F:GSF.TimeSeries.AlarmSeverity.Error">**Error**</td><td>1000</td><td>Indicates that an alarm reports bad data.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />