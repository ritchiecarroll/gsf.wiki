# AdoSecurityCache Class
 

Represents a secured inter-process cache for the security context needed by the <a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_IO_InterprocessCache">GSF.IO.InterprocessCache</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.Security.AdoSecurityCache<br />
**Namespace:**&nbsp;<a href="N_GSF_Security">GSF.Security</a><br />**Assembly:**&nbsp;GSF.Security (in GSF.Security.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class AdoSecurityCache : <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>
```

**VB**<br />
``` VB
Public Class AdoSecurityCache
	Inherits <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>
```

**C++**<br />
``` C++
public ref class AdoSecurityCache : public <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>
```

**F#**<br />
``` F#
type AdoSecurityCache =  
    class
        inherit <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Security.AdoSecurityCache = function();

Type.createClass(
	'GSF.Security.AdoSecurityCache',
	<a href="T_GSF_IO_InterprocessCache">GSF.IO.InterprocessCache</a>);
```

The AdoSecurityCache type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityCache__ctor">AdoSecurityCache</a></td><td>
Creates a new instance of the AdoSecurityCache with the specified number of *maximumConcurrentLocks*.</td></tr></table>&nbsp;
<a href="#adosecuritycache-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_AutoSave">AutoSave</a></td><td>
Gets or sets flag that determines if <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> should automatically initiate a save when <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a> has been updated.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Security_AdoSecurityCache_DataSet">DataSet</a></td><td>
Gets or sets the internal <a href="P_GSF_Security_AdoSecurityCache_DataSet">DataSet</a>; returned value will be a copy of the internal.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileData">FileData</a></td><td>
Gets or sets file data for the cache to be saved or that has been loaded.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_FileName">FileName</a></td><td>
Path and file name for the cache needing inter-process synchronization.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumConcurrentLocks">MaximumConcurrentLocks</a></td><td>
Gets the maximum concurrent reader locks allowed.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a></td><td>
Maximum retry attempts allowed for loading or saving cache file data.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_ReloadOnChange">ReloadOnChange</a></td><td>
Gets or sets flag that enables system to monitor for changes in <a href="P_GSF_IO_InterprocessCache_FileName">FileName</a> and automatically reload <a href="P_GSF_IO_InterprocessCache_FileData">FileData</a>.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a></td><td>
Wait interval, in milliseconds, before retrying load or save of cache file data.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr></table>&nbsp;
<a href="#adosecuritycache-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> object.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> object and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_AdoSecurityCache_GetCurrentCache">GetCurrentCache</a></td><td>
Loads the AdoSecurityCache for the current local user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Load">Load</a></td><td>
Initiates inter-process synchronized cache file load.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_AdoSecurityCache_LoadFileData">LoadFileData</a></td><td>
Handles deserialization of file from disk; virtual method allows customization (e.g., pre-load decryption and/or data merge).
 (Overrides <a href="M_GSF_IO_InterprocessCache_LoadFileData">InterprocessCache.LoadFileData(FileStream)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_AdoSecurityCache_Save">Save</a></td><td>
Initiates inter-process synchronized save of <a href="P_GSF_Security_AdoSecurityCache_DataSet">DataSet</a>.
 (Overrides <a href="M_GSF_IO_InterprocessCache_Save">InterprocessCache.Save()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_AdoSecurityCache_SaveFileData">SaveFileData</a></td><td>
Handles serialization of file to disk; virtual method allows customization (e.g., pre-save encryption and/or data merge).
 (Overrides <a href="M_GSF_IO_InterprocessCache_SaveFileData">InterprocessCache.SaveFileData(FileStream, Byte[])</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForLoad">WaitForLoad()</a></td><td>
Blocks current thread and waits for any pending load to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForLoad_1">WaitForLoad(Int32)</a></td><td>
Blocks current thread and waits for specified *millisecondsTimeout* for any pending load to complete.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForSave">WaitForSave()</a></td><td>
Blocks current thread and waits for any pending save to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForSave_1">WaitForSave(Int32)</a></td><td>
Blocks current thread and waits for specified *millisecondsTimeout* for any pending save to complete.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr></table>&nbsp;
<a href="#adosecuritycache-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#adosecuritycache-class">Back to Top</a>

## Remarks
This is a system cache that contains the last known security information loaded from the database related to users, roles and groups. This cache allows the <a href="T_GSF_Security_AdoSecurityProvider">AdoSecurityProvider</a> to start-up without database access using latest cached security context. Even though this cache contains role information for all users, it does not overlap information in the <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a> since the user role cache contains role assignments for a user at last login and is used for auditing.

## See Also


#### Reference
<a href="N_GSF_Security">GSF.Security Namespace</a><br />