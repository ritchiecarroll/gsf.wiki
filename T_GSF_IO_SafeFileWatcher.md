# SafeFileWatcher Class
 

Represents a wrapper around the native .NET <a href="http://msdn2.microsoft.com/en-us/library/x7t1d0ky" target="_blank">FileSystemWatcher</a> that avoids problems with dangling references when using a file watcher instance as a class member that never gets disposed.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.SafeFileWatcher<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>]
public class SafeFileWatcher : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>>
Public Class SafeFileWatcher
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>]
public ref class SafeFileWatcher : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/ms147612" target="_blank">SecurityCriticalAttribute</a>>]
type SafeFileWatcher =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.SafeFileWatcher = function();

Type.createClass(
	'GSF.IO.SafeFileWatcher',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The SafeFileWatcher type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher__ctor">SafeFileWatcher()</a></td><td>
Initializes a new instance of the SafeFileWatcher class.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher__ctor_1">SafeFileWatcher(String)</a></td><td>
Initializes a new instance of the SafeFileWatcher class, given the specified directory to monitor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher__ctor_2">SafeFileWatcher(String, String)</a></td><td>
Initializes a new instance of the SafeFileWatcher class, given the specified directory and type of files to monitor.</td></tr></table>&nbsp;
<a href="#safefilewatcher-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_EnableRaisingEvents">EnableRaisingEvents</a></td><td>
Gets or sets a value indicating whether the component is enabled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_Filter">Filter</a></td><td>
Gets or sets the filter string used to determine what files are monitored in a directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_IncludeSubdirectories">IncludeSubdirectories</a></td><td>
Gets or sets a value indicating whether subdirectories within the specified path should be monitored.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_InternalBufferSize">InternalBufferSize</a></td><td>
Gets or sets the size of the internal buffer.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_NotifyFilter">NotifyFilter</a></td><td>
Gets or sets the type of changes to watch for.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_Path">Path</a></td><td>
Gets or sets the path of the directory to watch.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_Site">Site</a></td><td>
Gets or sets an <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> for the SafeFileWatcher.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_SafeFileWatcher_SynchronizingObject">SynchronizingObject</a></td><td>
Gets or sets the object used to marshal the event handler calls issued as a result of a directory change.</td></tr></table>&nbsp;
<a href="#safefilewatcher-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher_BeginInit">BeginInit</a></td><td>
Begins the initialization of a SafeFileWatcher used on a form or used by another component. The initialization occurs at run time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher_Dispose">Dispose()</a></td><td>
Releases all the resources used by the SafeFileWatcher object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_SafeFileWatcher_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the SafeFileWatcher object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher_EndInit">EndInit</a></td><td>
Ends the initialization of a SafeFileWatcher used on a form or used by another component. The initialization occurs at run time.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_SafeFileWatcher_Finalize">Finalize</a></td><td>
Terminates SafeFileWatcher instance making sure to release unmanaged resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher_WaitForChanged">WaitForChanged(WatcherChangeTypes)</a></td><td>
A synchronous method that returns a structure that contains specific information on the change that occurred, given the type of change you want to monitor.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_SafeFileWatcher_WaitForChanged_1">WaitForChanged(WatcherChangeTypes, Int32)</a></td><td>
A synchronous method that returns a structure that contains specific information on the change that occurred, given the type of change you want to monitor and the time (in milliseconds) to wait before timing out.</td></tr></table>&nbsp;
<a href="#safefilewatcher-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_SafeFileWatcher_Changed">Changed</a></td><td>
Occurs when a file or directory in the specified <a href="P_GSF_IO_SafeFileWatcher_Path">Path</a> is changed.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_SafeFileWatcher_Created">Created</a></td><td>
Occurs when a file or directory in the specified <a href="P_GSF_IO_SafeFileWatcher_Path">Path</a> is created.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_SafeFileWatcher_Deleted">Deleted</a></td><td>
Occurs when a file or directory in the specified <a href="P_GSF_IO_SafeFileWatcher_Path">Path</a> is deleted.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_SafeFileWatcher_Error">Error</a></td><td>
Occurs when the internal buffer overflows.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_IO_SafeFileWatcher_Renamed">Renamed</a></td><td>
Occurs when a file or directory in the specified <a href="P_GSF_IO_SafeFileWatcher_Path">Path</a> is renamed.</td></tr></table>&nbsp;
<a href="#safefilewatcher-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#safefilewatcher-class">Back to Top</a>

## Remarks

The design goal of the SafeFileWatcher is to avoid accidental memory leaks caused by use of .NET's native file system watcher when used as a member of a class that consumers fail to properly dispose. If a class has a reference to a file watcher as a member variable and attaches to the file watcher's events, the file watcher will maintain a reference the parent class so it can call its event handler. If the parent class is not disposed properly, the file watcher will thusly not be disposed and will maintain the reference to the parent class - the garbage collector will never collect the parent because it has a valid reference and no collection means the parent finalizer will never get called and the file system watcher will never get disposed. Creating multiple instances of parent class and not disposing of them will cause a memory leak even with a properly designed disposable pattern. Using the SafeFileWatcher instead of directly using the FileSystemWatcher will resolve this potential issue.

Note that component model implementation is not fully replicated - if you are using a file system watcher on a design surface, this safety wrapper will usually not be needed. This class has benefit when a class will dynamically use a file watcher and needs to make sure any unmanaged resources get properly released even if a consumer neglects to call the dispose function.


## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />