# Ticks.AlignToMicrosecondDistribution Method 
 

Returns a floor-aligned microsecond distribution timestamp for given *timestamp*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Ticks">Ticks</a> AlignToMicrosecondDistribution(
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> samplesPerSecond
)
```

**VB**<br />
``` VB
Public Shared Function AlignToMicrosecondDistribution ( 
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	samplesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_Ticks">Ticks</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Ticks">Ticks</a> AlignToMicrosecondDistribution(
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> samplesPerSecond
)
```

**F#**<br />
``` F#
static member AlignToMicrosecondDistribution : 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        samplesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_Ticks">Ticks</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Ticks.AlignToMicrosecondDistribution = function(timestamp, samplesPerSecond);
```


#### Parameters
&nbsp;<dl><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Timestamp to align.</dd><dt>samplesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Samples per second to use for distribution.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Ticks">Ticks</a><br />A floor-aligned microsecond distribution timestamp for given *timestamp*.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />