# UserRoleCache Methods
 

The <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> object.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_Dispose_1">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> object and optionally releases the managed resources.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_IO_InterprocessCache_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a> object is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Security_UserRoleCache_GetCurrentCache">GetCurrentCache</a></td><td>
Loads the <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a> for the current local user.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_UserRoleCache_HashLoginID">HashLoginID</a></td><td>
Calculates the hash of the *userName* used as the key for the user roles dictionary.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_Load">Load</a></td><td>
Initiates inter-process synchronized cache file load.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_UserRoleCache_LoadFileData">LoadFileData</a></td><td>
Handles deserialization of file from disk; virtual method allows customization (e.g., pre-load decryption and/or data merge).
 (Overrides <a href="M_GSF_IO_InterprocessCache_LoadFileData">InterprocessCache.LoadFileData(FileStream)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_UserRoleCache_MergeLeft">MergeLeft</a></td><td>
Merge user roles from another <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a>, local cache taking precedence.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_UserRoleCache_MergeRight">MergeRight</a></td><td>
Merge user roles from another <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a>, other cache taking precedence.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_UserRoleCache_Save">Save</a></td><td>
Initiates inter-process synchronized save of user role cache.
 (Overrides <a href="M_GSF_IO_InterprocessCache_Save">InterprocessCache.Save()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Security_UserRoleCache_SaveFileData">SaveFileData</a></td><td>
Handles serialization of file to disk; virtual method allows customization (e.g., pre-save encryption and/or data merge).
 (Overrides <a href="M_GSF_IO_InterprocessCache_SaveFileData">InterprocessCache.SaveFileData(FileStream, Byte[])</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_UserRoleCache_SaveUserRole">SaveUserRole</a></td><td>
Serializes the *roles* for the given *userName* into the <a href="T_GSF_Security_UserRoleCache">UserRoleCache</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Security_UserRoleCache_TryGetUserRole">TryGetUserRole</a></td><td>
Attempts to retrieve access role for given *userName*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForLoad">WaitForLoad()</a></td><td>
Blocks current thread and waits for any pending load to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForLoad_1">WaitForLoad(Int32)</a></td><td>
Blocks current thread and waits for specified *millisecondsTimeout* for any pending load to complete.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForSave">WaitForSave()</a></td><td>
Blocks current thread and waits for any pending save to complete; wait time is `<a href="P_GSF_IO_InterprocessCache_RetryDelayInterval">RetryDelayInterval</a> * <a href="P_GSF_IO_InterprocessCache_MaximumRetryAttempts">MaximumRetryAttempts</a>`.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_IO_InterprocessCache_WaitForSave_1">WaitForSave(Int32)</a></td><td>
Blocks current thread and waits for specified *millisecondsTimeout* for any pending save to complete.
 (Inherited from <a href="T_GSF_IO_InterprocessCache">InterprocessCache</a>.)</td></tr></table>&nbsp;
<a href="#userrolecache-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#userrolecache-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Security_UserRoleCache">UserRoleCache Class</a><br /><a href="N_GSF_Security">GSF.Security Namespace</a><br />