# IArchive Interface
 

Defines a repository where time-series data is warehoused by a historian.

**Namespace:**&nbsp;<a href="N_GSF_Historian">GSF.Historian</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IArchive
```

**VB**<br />
``` VB
Public Interface IArchive
```

**C++**<br />
``` C++
public interface class IArchive
```

**F#**<br />
``` F#
type IArchive =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.IArchive = function();
GSF.Historian.IArchive.createInterface('GSF.Historian.IArchive');
```

The IArchive type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_Close">Close</a></td><td>
Closes the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_Open">Open</a></td><td>
Opens the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadData">ReadData(IEnumerable(Int32), DateTime, DateTime, Boolean)</a></td><td>
Reads time-series data from the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadData_1">ReadData(IEnumerable(Int32), String, String, Boolean)</a></td><td>
Reads time-series data from the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadData_2">ReadData(Int32, DateTime, DateTime, Boolean)</a></td><td>
Reads time-series data from the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadData_3">ReadData(Int32, String, String, Boolean)</a></td><td>
Reads time-series data from the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadMetaData">ReadMetaData</a></td><td>
Read meta information for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadMetaDataSummary">ReadMetaDataSummary</a></td><td>
Reads meta information summary for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadStateData">ReadStateData</a></td><td>
Reads state information for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_ReadStateDataSummary">ReadStateDataSummary</a></td><td>
Read state information summary for the specified *historianID*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_WriteData">WriteData</a></td><td>
Writes time-series data to the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_WriteMetaData">WriteMetaData</a></td><td>
Writes meta information for the specified *historianID* to the repository.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_IArchive_WriteStateData">WriteStateData</a></td><td>
Writes state information for the specified *historianID* to the repository.</td></tr></table>&nbsp;
<a href="#iarchive-interface">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Historian_IArchive_MetadataUpdated">MetadataUpdated</a></td><td>
Occurs when associated Metadata file is updated.</td></tr></table>&nbsp;
<a href="#iarchive-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian">GSF.Historian Namespace</a><br /><a href="T_GSF_Historian_IDataPoint">GSF.Historian.IDataPoint</a><br />