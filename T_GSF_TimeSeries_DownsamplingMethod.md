# DownsamplingMethod Enumeration
 

Down-sampling method enumeration.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum DownsamplingMethod
```

**VB**<br />
``` VB
Public Enumeration DownsamplingMethod
```

**C++**<br />
``` C++
public enum class DownsamplingMethod
```

**F#**<br />
``` F#
type DownsamplingMethod
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.DownsamplingMethod = function();
GSF.TimeSeries.DownsamplingMethod.createEnum('GSF.TimeSeries.DownsamplingMethod', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.TimeSeries.DownsamplingMethod.LastReceived">**LastReceived**</td><td>0</td><td>Down-samples to the last measurement received.</td></tr><tr><td /><td target="F:GSF.TimeSeries.DownsamplingMethod.Closest">**Closest**</td><td>1</td><td>Down-samples to the measurement closest to frame time.</td></tr><tr><td /><td target="F:GSF.TimeSeries.DownsamplingMethod.Filtered">**Filtered**</td><td>2</td><td>Down-samples by applying a user-defined value filter over all received measurements to anti-alias the results.</td></tr><tr><td /><td target="F:GSF.TimeSeries.DownsamplingMethod.BestQuality">**BestQuality**</td><td>3</td><td>Down-samples to the measurement that has the best quality closest to frame time.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />