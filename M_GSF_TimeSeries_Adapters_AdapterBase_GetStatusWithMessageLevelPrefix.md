# AdapterBase.GetStatusWithMessageLevelPrefix Method 
 

Gets status message with common time-series messaging prefix for given <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetStatusWithMessageLevelPrefix(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> status,
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level
)
```

**VB**<br />
``` VB
Public Shared Function GetStatusWithMessageLevelPrefix ( 
	status As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	level As <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetStatusWithMessageLevelPrefix(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ status, 
	<a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> level
)
```

**F#**<br />
``` F#
static member GetStatusWithMessageLevelPrefix : 
        status : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        level : <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a> -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Adapters.AdapterBase.GetStatusWithMessageLevelPrefix = function(status, level);
```


#### Parameters
&nbsp;<dl><dt>status</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Status message.</dd><dt>level</dt><dd>Type: <a href="T_GSF_Diagnostics_MessageLevel">GSF.Diagnostics.MessageLevel</a><br />Message level.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Status message with common time-series messaging prefix for given <a href="T_GSF_Diagnostics_MessageLevel">MessageLevel</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_AdapterBase">AdapterBase Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />