# ActiveMeasurementsTableLookup.LookupByDeviceID Method 
 

Gets all of the rows with the provided deviceID. Returns an empty set if the deviceID could not be found.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Data">GSF.TimeSeries.Data</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>> LookupByDeviceID(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> deviceId
)
```

**VB**<br />
``` VB
Public Function LookupByDeviceID ( 
	deviceId As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>)
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>^>^ LookupByDeviceID(
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> deviceId
)
```

**F#**<br />
``` F#
member LookupByDeviceID : 
        deviceId : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>> 

```

**JavaScript**<br />
``` JavaScript
function LookupByDeviceID(deviceId);
```


#### Parameters
&nbsp;<dl><dt>deviceId</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />the deviceID to lookup.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/7f2d84ta" target="_blank">DataRow</a>)<br />Returns an empty set if the deviceID could not be found.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Data_ActiveMeasurementsTableLookup">ActiveMeasurementsTableLookup Class</a><br /><a href="N_GSF_TimeSeries_Data">GSF.TimeSeries.Data Namespace</a><br />