# IAdapter.GetShortStatus Method 
 

Gets a short one-line adapter status.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetShortStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxLength
)
```

**VB**<br />
``` VB
Function GetShortStatus ( 
	maxLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetShortStatus(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxLength
)
```

**F#**<br />
``` F#
abstract GetShortStatus : 
        maxLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function GetShortStatus(maxLength);
```


#### Parameters
&nbsp;<dl><dt>maxLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Maximum number of available characters for display.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />A short one-line summary of the current adapter status.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IAdapter">IAdapter Interface</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />