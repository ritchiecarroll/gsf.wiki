# InterprocessCache Class
 

Represents a serialized data cache that can be saved or read from multiple applications using inter-process synchronization.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.InterprocessCache<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Security_AdoSecurityCache">GSF.Security.AdoSecurityCache</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Security_UserDataCache">GSF.Security.UserDataCache</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_Security_UserRoleCache">GSF.Security.UserRoleCache</a><br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class InterprocessCache : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Class InterprocessCache
	Implements <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public ref class InterprocessCache : <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type InterprocessCache =  
    class
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.InterprocessCache = function();

Type.createClass(
	'GSF.IO.InterprocessCache',
	null,
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>);
```

The InterprocessCache type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache__ctor">InterprocessCache()</a></td><td>
Creates a new instance of the InterprocessCache.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache__ctor_1">InterprocessCache(Int32)</a></td><td>
Creates a new instance of the InterprocessCache with the specified number of *maximumConcurrentLocks*.</td></tr></table>&nbsp;
<a href="#interprocesscache-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_AutoSave">AutoSave</a></td><td>
Gets or sets flag that determines if InterprocessCache should automatically initiate a save when <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a> has been updated.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileData">FileData</a></td><td>
Gets or sets file data for the cache to be saved or that has been loaded.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileName">FileName</a></td><td>
Path and file name for the cache needing inter-process synchronization.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumConcurrentLocks">MaximumConcurrentLocks</a></td><td>
Gets the maximum concurrent reader locks allowed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a></td><td>
Maximum retry attempts allowed for loading or saving cache file data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_ReloadOnChange">ReloadOnChange</a></td><td>
Gets or sets flag that enables system to monitor for changes in <a href="P_GSF_IO_InterprocessCache_FileName">FileName</a> and automatically reload <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a></td><td>
Wait interval, in milliseconds, before retrying load or save of cache file data.</td></tr></table>&nbsp;
<a href="#interprocesscache-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Dispose">Dispose()</a></td><td>
Releases all the resources used by the InterprocessCache object.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the InterprocessCache object and optionally releases the managed resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the InterprocessCache object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Object.Finalize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Load">Load</a></td><td>
Initiates inter-process synchronized cache file load.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_LoadFileData">LoadFileData</a></td><td>
Handles deserialization of file from disk; virtual method allows customization (e.g., pre-load decryption and/or data merge).</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Save">Save</a></td><td>
Initiates inter-process synchronized cache file save.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_SaveFileData">SaveFileData</a></td><td>
Handles serialization of file to disk; virtual method allows customization (e.g., pre-save encryption and/or data merge).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForLoad">WaitForLoad()</a></td><td>
Blocks current thread and waits for any pending load to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForLoad_1">WaitForLoad(Int32)</a></td><td>
Blocks current thread and waits for specified *millisecondsTimeout* for any pending load to complete.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForSave">WaitForSave()</a></td><td>
Blocks current thread and waits for any pending save to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForSave_1">WaitForSave(Int32)</a></td><td>
Blocks current thread and waits for specified *millisecondsTimeout* for any pending save to complete.</td></tr></table>&nbsp;
<a href="#interprocesscache-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_InterprocessCache_DefaultMaximumRetryAttempts">DefaultMaximumRetryAttempts</a></td><td>
Default maximum retry attempts allowed for loading InterprocessCache.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_IO_InterprocessCache_DefaultRetryDelayInterval">DefaultRetryDelayInterval</a></td><td>
Default wait interval, in milliseconds, before retrying load of InterprocessCache.</td></tr></table>&nbsp;
<a href="#interprocesscache-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#interprocesscache-class">Back to Top</a>

## Remarks
Note that all file data in this class gets serialized to and from memory, as such, the design intention for this class is for use with smaller data sets such as serialized lists or dictionaries that need inter-process synchronized loading and saving.

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />