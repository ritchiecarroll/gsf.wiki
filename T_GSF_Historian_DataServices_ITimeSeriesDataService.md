# ITimeSeriesDataService Interface
 

Defines a REST web service for time-series data.

**Namespace:**&nbsp;<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
public interface ITimeSeriesDataService
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>
Public Interface ITimeSeriesDataService
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>]
public interface class ITimeSeriesDataService
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms554648" target="_blank">ServiceContractAttribute</a>>]
type ITimeSeriesDataService =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.DataServices.ITimeSeriesDataService = function();
GSF.Historian.DataServices.ITimeSeriesDataService.createInterface('GSF.Historian.DataServices.ITimeSeriesDataService');
```

The ITimeSeriesDataService type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadRangeCurrentTimeSeriesDataAsJson">ReadRangeCurrentTimeSeriesDataAsJson</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadRangeCurrentTimeSeriesDataAsXml">ReadRangeCurrentTimeSeriesDataAsXml</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadRangeHistoricTimeSeriesDataAsJson">ReadRangeHistoricTimeSeriesDataAsJson</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadRangeHistoricTimeSeriesDataAsXml">ReadRangeHistoricTimeSeriesDataAsXml</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectCurrentTimeSeriesDataAsJson">ReadSelectCurrentTimeSeriesDataAsJson</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectCurrentTimeSeriesDataAsXml">ReadSelectCurrentTimeSeriesDataAsXml</a></td><td>
Reads current time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsJson">ReadSelectHistoricTimeSeriesDataAsJson</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsJsonPost">ReadSelectHistoricTimeSeriesDataAsJsonPost</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_ReadSelectHistoricTimeSeriesDataAsXml">ReadSelectHistoricTimeSeriesDataAsXml</a></td><td>
Reads historic time-series data from the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a> and sends it in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_WriteTimeSeriesDataAsJson">WriteTimeSeriesDataAsJson</a></td><td>
Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Json</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_DataServices_ITimeSeriesDataService_WriteTimeSeriesDataAsXml">WriteTimeSeriesDataAsXml</a></td><td>
Writes *data* received in <a href="http://msdn2.microsoft.com/en-us/library/bb550185" target="_blank">Xml</a> format to the <a href="P_GSF_Historian_DataServices_DataService_Archive">Archive</a>.</td></tr></table>&nbsp;
<a href="#itimeseriesdataservice-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_DataServices">GSF.Historian.DataServices Namespace</a><br /><a href="T_GSF_Historian_DataServices_SerializableTimeSeriesData">GSF.Historian.DataServices.SerializableTimeSeriesData</a><br />