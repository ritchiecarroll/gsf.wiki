# Ticks.MicrosecondDistribution Method 
 

Gets a sub-second time distribution in microseconds for the specified *samplesPerSecond*.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] MicrosecondDistribution(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> samplesPerSecond
)
```

**VB**<br />
``` VB
Public Shared Function MicrosecondDistribution ( 
	samplesPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>()
```

**C++**<br />
``` C++
public:
static array<<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>>^ MicrosecondDistribution(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> samplesPerSecond
)
```

**F#**<br />
``` F#
static member MicrosecondDistribution : 
        samplesPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>[] 

```

**JavaScript**<br />
``` JavaScript
GSF.Ticks.MicrosecondDistribution = function(samplesPerSecond);
```


#### Parameters
&nbsp;<dl><dt>samplesPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Samples per second.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>[]<br />Array of sub-second time distribution in microseconds.

## See Also


#### Reference
<a href="T_GSF_Ticks">Ticks Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />