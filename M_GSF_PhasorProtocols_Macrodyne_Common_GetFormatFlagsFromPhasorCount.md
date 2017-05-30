# Common.GetFormatFlagsFromPhasorCount Method 
 

Gets set of ONLINE data format flags based on the specified number of phasors.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a> GetFormatFlagsFromPhasorCount(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Shared Function GetFormatFlagsFromPhasorCount ( 
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a> GetFormatFlagsFromPhasorCount(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**F#**<br />
``` F#
static member GetFormatFlagsFromPhasorCount : 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.Common.GetFormatFlagsFromPhasorCount = function(count);
```


#### Parameters
&nbsp;<dl><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total number phasors.</dd></dl>

#### Return Value
Type: <a href="T_GSF_PhasorProtocols_Macrodyne_OnlineDataFormatFlags">OnlineDataFormatFlags</a><br />ONLINE data format flags based on the specified number of phasors.

## Remarks
This function always includes TimestampEnabled as part of the format flags.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_Common">Common Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />