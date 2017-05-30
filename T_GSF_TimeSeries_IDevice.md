# IDevice Interface
 

Represents a device that acts as a source of <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>s.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries">GSF.TimeSeries</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IDevice
```

**VB**<br />
``` VB
Public Interface IDevice
```

**C++**<br />
``` C++
public interface class IDevice
```

**F#**<br />
``` F#
type IDevice =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.IDevice = function();
GSF.TimeSeries.IDevice.createInterface('GSF.TimeSeries.IDevice');
```

The IDevice type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_DataQualityErrors">DataQualityErrors</a></td><td>
Gets or sets total data quality errors of this IDevice.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_DeviceErrors">DeviceErrors</a></td><td>
Gets or sets total device errors of this IDevice.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_MeasurementsDefined">MeasurementsDefined</a></td><td>
Gets or sets the number of measurements (per frame) defined for this IDevice.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_MeasurementsExpected">MeasurementsExpected</a></td><td>
Gets or sets total measurements expected to have been received for this IDevice.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_MeasurementsReceived">MeasurementsReceived</a></td><td>
Gets or sets total measurements received for this IDevice.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_MeasurementsWithError">MeasurementsWithError</a></td><td>
Gets or sets the number of measurements recevied while this IDevice was reporting errors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_IDevice_TimeQualityErrors">TimeQualityErrors</a></td><td>
Gets or sets total time quality errors of this IDevice.</td></tr></table>&nbsp;
<a href="#idevice-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries">GSF.TimeSeries Namespace</a><br />