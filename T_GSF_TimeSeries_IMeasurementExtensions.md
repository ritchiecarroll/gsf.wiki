# IMeasurementExtensions Class
 

Defines static extension functions for <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> implementations.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.IMeasurementExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class IMeasurementExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class IMeasurementExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class IMeasurementExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type IMeasurementExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.IMeasurementExtensions = function();

Type.createClass(
	'GSF.TimeSeries.IMeasurementExtensions');
```

The IMeasurementExtensions type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_GetSignalType">GetSignalType</a></td><td>
Gets a unique (run-time only) signal type ID for the given *measurement* useful for sorting.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_IsCalculated">IsCalculated</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">CalculatedValue</a> is set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_IsDiscarded">IsDiscarded</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">DiscardedValue</a> is set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_MeasurementKeys">MeasurementKeys</a></td><td>
Returns the <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> values of a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> enumeration.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_RuntimeSignalID">RuntimeSignalID</a></td><td>
Returns the measurement ID if defined, otherwise the run-time signal ID associated with the measurement key.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetAdder">SetAdder</a></td><td>
Sets the adder (i.e., "b" of y = mx + b) for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetKey">SetKey</a></td><td>
Sets the associated <a href="T_GSF_TimeSeries_MeasurementKey">MeasurementKey</a> for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetMultiplier">SetMultiplier</a></td><td>
Sets the multiplier (i.e., "m" of y = mx + b) for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_SetTagName">SetTagName</a></td><td>
Sets the tag name for a <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_TimestampQualityIsGood">TimestampQualityIsGood</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">BadTime</a> is not set.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_TimeSeries_IMeasurementExtensions_ValueQualityIsGood">ValueQualityIsGood</a></td><td>
Returns `true` if <a href="T_GSF_TimeSeries_MeasurementStateFlags">BadData</a> is not set.</td></tr></table>&nbsp;
<a href="#imeasurementextensions-class">Back to Top</a>

## Remarks
These helper functions map to the previously defined corresponding properties to help with the transition of <a href="T_GSF_TimeSeries_MeasurementStateFlags">MeasurementStateFlags</a>.

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />