# ITimeSeriesValue(*T*) Interface
 

Represents the fundamental typed interface for a time-series value.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface ITimeSeriesValue<T> : <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>

```

**VB**<br />
``` VB
Public Interface ITimeSeriesValue(Of T)
	Inherits <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>
```

**C++**<br />
``` C++
generic<typename T>
public interface class ITimeSeriesValue : <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>
```

**F#**<br />
``` F#
type ITimeSeriesValue<'T> =  
    interface
        interface <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>
    end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the time-series value.</dd></dl>&nbsp;
The ITimeSeriesValue(T) type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ITimeSeriesValue_ID">ID</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based signal ID of this ITimeSeriesValue(T).
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ITimeSeriesValue_Timestamp">Timestamp</a></td><td>
Gets or sets exact timestamp, in ticks, of the data represented by this ITimeSeriesValue(T).
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_ITimeSeriesValue_1_Value">Value</a></td><td>
Gets or sets the raw typed value of this ITimeSeriesValue(T).</td></tr></table>&nbsp;
<a href="#itimeseriesvalue(*t*)-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_ITimeSeriesValue_GetHashCode">GetHashCode</a></td><td>
Get the hash code for the <a href="P_GSF_TimeSeries_ITimeSeriesValue_ID">ID</a>.
 (Inherited from <a href="T_GSF_TimeSeries_ITimeSeriesValue">ITimeSeriesValue</a>.)</td></tr></table>&nbsp;
<a href="#itimeseriesvalue(*t*)-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />