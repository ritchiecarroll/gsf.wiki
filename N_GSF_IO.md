# GSF.IO Namespace
 

Contains classes and extension functions used to simplify and standardize operations related to files and streams.


## Classes
&nbsp;<table><tr><th></th><th>Class</th><th>Description</th></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_BlockAllocatedMemoryStream">BlockAllocatedMemoryStream</a></td><td>
Defines a stream whose backing store is memory. Externally this class operates similar to a <a href="http://msdn2.microsoft.com/en-us/library/9a84386f" target="_blank">MemoryStream</a>, internally it uses dynamically allocated buffer blocks instead of one large contiguous array of data.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_CachedFileStream">CachedFileStream</a></td><td>
Represents a file stream that caches recently used blocks in memory.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_ExportDestination">ExportDestination</a></td><td>
Represents a destination location when exporting data using <a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_FilePath">FilePath</a></td><td>
Contains File and Path manipulation methods.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_FileProcessor">FileProcessor</a></td><td>
Tracks files processed in a list of directories, and notifies when new files become available to be processed.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_FileProcessorEventArgs">FileProcessorEventArgs</a></td><td>
Arguments to events triggered by the <a href="T_GSF_IO_FileProcessor">FileProcessor</a>.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_InterprocessCache">InterprocessCache</a></td><td>
Represents a serialized data cache that can be saved or read from multiple applications using inter-process synchronization.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T)</a></td><td>
An abstract class that defines the read/write capabilities for ISAM (Indexed Sequential Access Method) file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_IO_LogFile">LogFile</a></td><td>
Represents a file that can be used for logging messages in real-time.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")![Code example](media/CodeExample.png "Code example")</td><td><a href="T_GSF_IO_MultipleDestinationExporter">MultipleDestinationExporter</a></td><td>
Handles the exporting of a file to multiple destinations that are defined in the config file.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_Outage">Outage</a></td><td>
Represents an outage as a start time and an end time.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_OutageLog">OutageLog</a></td><td>
Represents a persisted log of outages as a list of start and stop times.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_OutageLogProcessor">OutageLogProcessor</a></td><td>
Represents a thread-safe <a href="T_GSF_IO_OutageLog">OutageLog</a> processor that will operate on each <a href="T_GSF_IO_Outage">Outage</a> with a consumer provided function on independent threads.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_RunTimeLog">RunTimeLog</a></td><td>
Represents a persisted run-time log that tracks last start, stop and running times.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher</a></td><td>
Represents a wrapper around the native .NET <a href="http://msdn2.microsoft.com/en-us/library/x7t1d0ky" target="_blank">FileSystemWatcher</a> that avoids problems with dangling references when using a file watcher instance as a class member that never gets disposed.</td></tr><tr><td>![Public class](media/pubclass.gif "Public class")</td><td><a href="T_GSF_IO_StreamExtensions">StreamExtensions</a></td><td>
Defines extension functions related to <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> manipulation.</td></tr></table>

## Enumerations
&nbsp;<table><tr><th></th><th>Enumeration</th><th>Description</th></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_IO_FileEnumerationStrategy">FileEnumerationStrategy</a></td><td>
Defines strategies for enumerating files in the watch directories.</td></tr><tr><td>![Public enumeration](media/pubenumeration.gif "Public enumeration")</td><td><a href="T_GSF_IO_LogFileFullOperation">LogFileFullOperation</a></td><td>
Specifies the operation to be performed on the <a href="T_GSF_IO_LogFile">LogFile</a> when it is full.</td></tr></table>&nbsp;
