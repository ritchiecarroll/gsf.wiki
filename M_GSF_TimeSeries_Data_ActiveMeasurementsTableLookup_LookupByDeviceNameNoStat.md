# ActiveMeasurementsTableLookup.LookupByDeviceNameNoStat Method 
 

Gets all of the rows with the provided device name. This will exclude all ActiveMeasurements that are classified as SignalType='STAT'. This is because 'STAT's are not associated with a device in the database. Returns an empty set if the deviceID could not be found.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Data">GSF.TimeSeries.Data</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>> LookupByDeviceNameNoStat(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> deviceName
)
```

**VB**<br />
``` VB
Public Function LookupByDeviceNameNoStat ( 
	deviceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^>^ LookupByDeviceNameNoStat(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ deviceName
)
```

**F#**<br />
``` F#
member LookupByDeviceNameNoStat : 
        deviceName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>> 

```

**JavaScript**<br />
``` JavaScript
function LookupByDeviceNameNoStat(deviceName);
```


#### Parameters
&nbsp;<dl><dt>deviceName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />the device to lookup.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>)<br />Returns an empty set if the device could not be found.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Data_ActiveMeasurementsTableLookup">ActiveMeasurementsTableLookup Class</a><br /><a href="N_GSF_TimeSeries_Data">GSF.TimeSeries.Data Namespace</a><br />