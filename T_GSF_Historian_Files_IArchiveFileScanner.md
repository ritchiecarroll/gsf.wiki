# IArchiveFileScanner Interface
 

Represents a scanner that reads data points from an archive file for a given time range.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Files">GSF.Historian.Files</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IArchiveFileScanner
```

**VB**<br />
``` VB
Public Interface IArchiveFileScanner
```

**C++**<br />
``` C++
public interface class IArchiveFileScanner
```

**F#**<br />
``` F#
type IArchiveFileScanner =  interface end
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Files.IArchiveFileScanner = function();
GSF.Historian.Files.IArchiveFileScanner.createInterface('GSF.Historian.Files.IArchiveFileScanner');
```

The IArchiveFileScanner type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_IArchiveFileScanner_DataReadExceptionHandler">DataReadExceptionHandler</a></td><td>
Gets or sets the handler used to handle errors that occur while scanning the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_IArchiveFileScanner_EndTime">EndTime</a></td><td>
Gets or sets the maximum value of the timestamps of the data points returned by the scanner.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_IArchiveFileScanner_FileAllocationTable">FileAllocationTable</a></td><td>
Gets or sets the file allocation table of the file that this scanner is reading from.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_IArchiveFileScanner_HistorianIDs">HistorianIDs</a></td><td>
Gets or sets the collection of point IDs to be scanned from the file.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_IArchiveFileScanner_ResumeFrom">ResumeFrom</a></td><td>
Gets or sets the data point from which to resume the scan if it was interrupted by a rollover.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Historian_Files_IArchiveFileScanner_StartTime">StartTime</a></td><td>
Gets or sets the minimum value of the timestamps of the data points returned by the scanner.</td></tr></table>&nbsp;
<a href="#iarchivefilescanner-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Files_IArchiveFileScanner_Read">Read</a></td><td>
Reads all <a href="T_GSF_Historian_IDataPoint">IDataPoint</a>s for the specified historian IDs.</td></tr></table>&nbsp;
<a href="#iarchivefilescanner-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Historian_Files">GSF.Historian.Files Namespace</a><br />