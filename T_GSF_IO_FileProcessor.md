# FileProcessor Class
 

Tracks files processed in a list of directories, and notifies when new files become available to be processed.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.FileProcessor<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class FileProcessor : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public NotInheritable Class FileProcessor
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class FileProcessor sealed : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type FileProcessor =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.FileProcessor = function();

Type.createClass(
	'GSF.IO.FileProcessor',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The FileProcessor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor__ctor">FileProcessor</a></td><td>
Creates a new instance of the FileProcessor class.</td></tr></table>&nbsp;
<a href="#fileprocessor-class">Back to Top</a>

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
Gets the list of directories currently being tracked by the FileProcessor.</td></tr></table>&nbsp;
<a href="#fileprocessor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor_AddTrackedDirectory">AddTrackedDirectory</a></td><td>
Adds a directory to the list of directories tracked by this FileProcessor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor_ClearTrackedDirectories">ClearTrackedDirectories</a></td><td>
Empties the list of directories tracked by this FileProcessor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor_Dispose">Dispose</a></td><td>
Releases all the resources used by the FileProcessor object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor_EnumerateWatchDirectories">EnumerateWatchDirectories</a></td><td>
Forces enumeration of directories currently being watched.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor_RemoveTrackedDirectory">RemoveTrackedDirectory</a></td><td>
Removes a directory from the list of directories tracked by this FileProcessor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_FileProcessor_StopEnumeration">StopEnumeration</a></td><td>
Stops all enumeration operations that are currently running.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#fileprocessor-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_FileProcessor_Error">Error</a></td><td>
Event triggered when an unexpected error occurs during normal operation of the FileProcessor.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_FileProcessor_Processing">Processing</a></td><td>
Event triggered when a file is to be processed.</td></tr></table>&nbsp;
<a href="#fileprocessor-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_FileProcessor_DefaultCachePath">DefaultCachePath</a></td><td>
Default value for the <a href="P_GSF_IO_FileProcessor_CachePath">CachePath</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_FileProcessor_DefaultEnumerationStrategy">DefaultEnumerationStrategy</a></td><td>
Default value for the <a href="P_GSF_IO_FileProcessor_EnumerationStrategy">EnumerationStrategy</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_FileProcessor_DefaultFilter">DefaultFilter</a></td><td>
Default value for the <a href="P_GSF_IO_FileProcessor_Filter">Filter</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_FileProcessor_DefaultInternalBufferSize">DefaultInternalBufferSize</a></td><td>
Default value for the <a href="P_GSF_IO_FileProcessor_InternalBufferSize">InternalBufferSize</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_FileProcessor_DefaultMaxFragmentation">DefaultMaxFragmentation</a></td><td>
Default value for the <a href="P_GSF_IO_FileProcessor_MaxFragmentation">MaxFragmentation</a> property.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_FileProcessor_DefaultTrackChanges">DefaultTrackChanges</a></td><td>
Default value for the <a href="P_GSF_IO_FileProcessor_TrackChanges">TrackChanges</a> property.</td></tr></table>&nbsp;
<a href="#fileprocessor-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#fileprocessor-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />