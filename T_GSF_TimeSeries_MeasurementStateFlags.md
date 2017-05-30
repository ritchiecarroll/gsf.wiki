# MeasurementStateFlags Enumeration
 

Measurement state flags.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum MeasurementStateFlags
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>
Public Enumeration MeasurementStateFlags
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>]
public enum class MeasurementStateFlags
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/dk06fkbc" target="_blank">FlagsAttribute</a>>]
type MeasurementStateFlags
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.MeasurementStateFlags = function();
GSF.TimeSeries.MeasurementStateFlags.createEnum('GSF.TimeSeries.MeasurementStateFlags', true);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.Normal">**Normal**</td><td>0</td><td>Defines normal state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.BadData">**BadData**</td><td>1</td><td>Defines bad data state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.SuspectData">**SuspectData**</td><td>2</td><td>Defines suspect data state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.OverRangeError">**OverRangeError**</td><td>4</td><td>Defines over range error, i.e., unreasonable high value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UnderRangeError">**UnderRangeError**</td><td>8</td><td>Defines under range error, i.e., unreasonable low value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.AlarmHigh">**AlarmHigh**</td><td>16</td><td>Defines alarm for high value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.AlarmLow">**AlarmLow**</td><td>32</td><td>Defines alarm for low value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.WarningHigh">**WarningHigh**</td><td>64</td><td>Defines warning for high value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.WarningLow">**WarningLow**</td><td>128</td><td>Defines warning for low value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.FlatlineAlarm">**FlatlineAlarm**</td><td>256</td><td>Defines alarm for flat-lined value, i.e., latched value test alarm.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.ComparisonAlarm">**ComparisonAlarm**</td><td>512</td><td>Defines comparison alarm, i.e., outside threshold of comparison with a real-time value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.ROCAlarm">**ROCAlarm**</td><td>1024</td><td>Defines rate-of-change alarm.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.ReceivedAsBad">**ReceivedAsBad**</td><td>2048</td><td>Defines bad value received.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.CalculatedValue">**CalculatedValue**</td><td>4096</td><td>Defines calculated value state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.CalculationError">**CalculationError**</td><td>8192</td><td>Defines calculation error with the value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.CalculationWarning">**CalculationWarning**</td><td>16384</td><td>Defines calculation warning with the value.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.ReservedQualityFlag">**ReservedQualityFlag**</td><td>32768</td><td>Defines reserved quality flag.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.BadTime">**BadTime**</td><td>65536</td><td>Defines bad time state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.SuspectTime">**SuspectTime**</td><td>131072</td><td>Defines suspect time state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.LateTimeAlarm">**LateTimeAlarm**</td><td>262144</td><td>Defines late time alarm.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.FutureTimeAlarm">**FutureTimeAlarm**</td><td>524288</td><td>Defines future time alarm.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UpSampled">**UpSampled**</td><td>1048576</td><td>Defines up-sampled state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.DownSampled">**DownSampled**</td><td>2097152</td><td>Defines down-sampled state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.DiscardedValue">**DiscardedValue**</td><td>4194304</td><td>Defines discarded value state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.ReservedTimeFlag">**ReservedTimeFlag**</td><td>8388608</td><td>Defines reserved time flag.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UserDefinedFlag1">**UserDefinedFlag1**</td><td>16777216</td><td>Defines user defined flag 1.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UserDefinedFlag2">**UserDefinedFlag2**</td><td>33554432</td><td>Defines user defined flag 2.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UserDefinedFlag3">**UserDefinedFlag3**</td><td>67108864</td><td>Defines user defined flag 3.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UserDefinedFlag4">**UserDefinedFlag4**</td><td>134217728</td><td>Defines user defined flag 4.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.UserDefinedFlag5">**UserDefinedFlag5**</td><td>268435456</td><td>Defines user defined flag 5.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.SystemError">**SystemError**</td><td>536870912</td><td>Defines system error state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.SystemWarning">**SystemWarning**</td><td>1073741824</td><td>Defines system warning state.</td></tr><tr><td /><td target="F:GSF.TimeSeries.MeasurementStateFlags.MeasurementError">**MeasurementError**</td><td>2147483648</td><td>Defines measurement error flag.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />