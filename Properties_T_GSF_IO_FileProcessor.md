# FileProcessor Properties
 

The <a href="T_GSF_IO_FileProcessor">FileProcessor</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_CachePath">CachePath</a></td><td>
Gets or sets the path to the cache where the list of processed files will be persisted.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_EnumerationStrategy">EnumerationStrategy</a></td><td>
Gets or sets the strategy to use to enumerate files in the watch directories.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_EnumerationThreads">EnumerationThreads</a></td><td>
Gets the number of enumeration threads currently running.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_Filter">Filter</a></td><td>
Gets or sets the filter used to determine whether a file should be processed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_FilterMethod">FilterMethod</a></td><td>
Gets or sets the user-defined method by which to filter files before raising the <a href="E_GSF_IO_FileProcessor_Processing">Processing</a> event.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_InternalBufferSize">InternalBufferSize</a></td><td>
Gets or sets the internal buffer size of each of the <a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher</a>s instantiated by this file processor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_LastCompactDuration">LastCompactDuration</a></td><td>
Gets the amount of time spent during the last operation to compact the set of processed files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_LastCompactTime">LastCompactTime</a></td><td>
Gets the time at which the last operation to compact the set of processed files occurred.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_MaxFragmentation">MaxFragmentation</a></td><td>
Gets or sets the maximum amount of fragmentation allowed before compacting the lookup table for processed files.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_MaxThreadCount">MaxThreadCount</a></td><td>
Gets or sets the maximum number of threads used for file processing and enumeration.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_ProcessedFileCount">ProcessedFileCount</a></td><td>
Gets the number of files processed by the file processor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_RequeuedFileCount">RequeuedFileCount</a></td><td>
Gets the number of times files that are being requeued by the file processor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_SkippedFileCount">SkippedFileCount</a></td><td>
Gets the number of files skipped by the file processor.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_TrackChanges">TrackChanges</a></td><td>
Gets or sets a flag that determines whether files should be processed on change.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_FileProcessor_TrackedDirectories">TrackedDirectories</a></td><td>
Gets the list of directories currently being tracked by the <a href="T_GSF_IO_FileProcessor">FileProcessor</a>.</td></tr></table>&nbsp;
<a href="#fileprocessor-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_IO_FileProcessor">FileProcessor Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />