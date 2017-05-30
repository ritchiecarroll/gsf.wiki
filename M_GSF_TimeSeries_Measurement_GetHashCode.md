# Measurement.GetHashCode Method 
 

Serves as a hash function for the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GetHashCode()
```

**VB**<br />
``` VB
Public Overrides Function GetHashCode As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GetHashCode() override
```

**F#**<br />
``` F#
abstract GetHashCode : unit -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override GetHashCode : unit -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function GetHashCode();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A hash code for the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.

#### Implements
<a href="M_GSF_TimeSeries_ITimeSeriesValue_GetHashCode">ITimeSeriesValue.GetHashCode()</a><br />

## Remarks
Hash code based on value of measurement.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />