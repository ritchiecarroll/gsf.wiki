# Measurement.CompareTo Method (ITimeSeriesValue)
 

Compares the <a href="T_GSF_TimeSeries_Measurement">Measurement</a> with an <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a> other
)
```

**VB**<br />
``` VB
Public Function CompareTo ( 
	other As <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CompareTo(
	<a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>^ other
) sealed
```

**F#**<br />
``` F#
abstract CompareTo : 
        other : <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override CompareTo : 
        other : <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a> -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function CompareTo(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_GSF_TimeSeries_ITimeSeriesValue">GSF.TimeSeries.ITimeSeriesValue</a><br />The <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a> to compare with the current <a href="T_GSF_TimeSeries_Measurement">Measurement</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A 32-bit signed integer that indicates the relative order of the objects being compared.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">IComparable(T).CompareTo(T)</a><br />

## Remarks
Measurement implementations should compare by hash code.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Measurement">Measurement Class</a><br /><a href="Overload_GSF_TimeSeries_Measurement_CompareTo">CompareTo Overload</a><br /><a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />