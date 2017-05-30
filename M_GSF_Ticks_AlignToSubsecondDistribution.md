# Ticks.AlignToSubsecondDistribution Method 
 

Returns a floor-aligned sub-second distribution timestamp for given *timestamp*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Ticks">Ticks</a> AlignToSubsecondDistribution(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> samplesPerSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> timeResolution
)
```

**VB**<br />
``` VB
Public Shared Function AlignToSubsecondDistribution ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	samplesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	timeResolution As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a>
) As <a href="T_GSF_Ticks">Ticks</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Ticks">Ticks</a> AlignToSubsecondDistribution(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> samplesPerSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> timeResolution
)
```

**F#**<br />
``` F#
static member AlignToSubsecondDistribution : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        samplesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        timeResolution : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> -> <a href="T_GSF_Ticks">Ticks</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Ticks.AlignToSubsecondDistribution = function(timestamp, samplesPerSecond, timeResolution);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp to align.</dd><dt>samplesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Samples per second to use for distribution.</dd><dt>timeResolution</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />Defines the time resolution to use when aligning *timestamp* to its proper distribution timestamp.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Ticks">Ticks</a><br />A floor-aligned sub-second distribution timestamp for given *timestamp*.

## Remarks
Time resolution value is typically a power of 10 based on the number of ticks per the desired resolution. The following table defines common resolutions and their respective *timeResolution* values:
&nbsp;<table><tr><th>Resolution</th><th>Time Resolution Value</th></tr><tr><td>Seconds</td><td><a href="F_GSF_Ticks_PerSecond">PerSecond</a></td></tr><tr><td>Milliseconds</td><td><a href="F_GSF_Ticks_PerMillisecond">PerMillisecond</a></td></tr><tr><td>Microseconds</td><td><a href="F_GSF_Ticks_PerMicrosecond">PerMicrosecond</a></td></tr><tr><td>Ticks</td><td>0</td></tr></table>&nbsp;
If source timestamps have variation, i.e., they are not aligned within common distributions, the *timeResolution* can be adjusted to include slack to accommodate the variance. When including slack in the time resolution, the value will depend on the *samplesPerSecond*, for example: you could use 330,000 for 30 samples per second, 160,000 for 60 samples per second, and 80,000 for 120 samples per second. Actual slack value may need to be more or less depending on the size of the source timestamp variation.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />