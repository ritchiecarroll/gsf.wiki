# DeviceStatisticsHelper(*T*) Class
 

Helper class for calculating device statistics.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Statistics.DeviceStatisticsHelper(T)<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class DeviceStatisticsHelper<T>
where T : class, <a href="T_GSF_TimeSeries_IDevice">IDevice</a>

```

**VB**<br />
``` VB
Public Class DeviceStatisticsHelper(Of T As {Class, <a href="T_GSF_TimeSeries_IDevice">IDevice</a>})
```

**C++**<br />
``` C++
generic<typename T>
where T : ref class, <a href="T_GSF_TimeSeries_IDevice">IDevice</a>
public ref class DeviceStatisticsHelper
```

**F#**<br />
``` F#
type DeviceStatisticsHelper<'T when 'T : not struct and <a href="T_GSF_TimeSeries_IDevice">IDevice</a>> =  class end
```

**JavaScript**<br />
``` JavaScript

```


#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>The type of the devices whose statistics are to be calculated.</dd></dl>&nbsp;
The DeviceStatisticsHelper(T) type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1__ctor">DeviceStatisticsHelper(T)</a></td><td>
Creates a new instance of the DeviceStatisticsHelper(T) class.</td></tr></table>&nbsp;
<a href="#devicestatisticshelper(*t*)-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Device">Device</a></td><td>
Gets the device whose statistics are being calculated using this helper.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_ExpectedMeasurementsPerSecond">ExpectedMeasurementsPerSecond</a></td><td>
Gets or sets the number of measurements expected to be received from the device per second.</td></tr></table>&nbsp;
<a href="#devicestatisticshelper(*t*)-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_AddToMeasurementsReceived">AddToMeasurementsReceived</a></td><td>
Increases the count of the number of measurements received from the device.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_AddToMeasurementsWithError">AddToMeasurementsWithError</a></td><td>
Increases the count of the number of measurements received while the device is reporting errors.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Reset">Reset()</a></td><td>
Resets the member variables used to track statistics for the device wrapped by this helper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Reset_1">Reset(Int64)</a></td><td>
Resets the member variables used to track statistics for the device wrapped by this helper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Update">Update()</a></td><td>
Updates the statistics for the number of measurements received and the number of measurements expected in the <a href="T_GSF_TimeSeries_IDevice">IDevice</a> wrapped by this helper.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Statistics_DeviceStatisticsHelper_1_Update_1">Update(Int64)</a></td><td>
Updates the statistics for the number of measurements received and the number of measurements expected in the <a href="T_GSF_TimeSeries_IDevice">IDevice</a> wrapped by this helper.</td></tr></table>&nbsp;
<a href="#devicestatisticshelper(*t*)-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#devicestatisticshelper(*t*)-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Statistics">GSF.TimeSeries.Statistics Namespace</a><br />