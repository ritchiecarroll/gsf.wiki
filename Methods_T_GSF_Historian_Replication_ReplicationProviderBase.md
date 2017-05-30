# ReplicationProviderBase Methods
 

The <a href="T_GSF_Historian_Replication_ReplicationProviderBase">ReplicationProviderBase</a> type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Adapters_Adapter_Dispose">Dispose()</a></td><td>
Releases all the resources used by the <a href="T_GSF_Adapters_Adapter">Adapter</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the replication provider and optionally releases the managed resources.
 (Overrides <a href="M_GSF_Adapters_Adapter_Dispose_1">Adapter.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_Finalize">Finalize</a></td><td>
Releases the unmanaged resources before the <a href="T_GSF_Adapters_Adapter">Adapter</a> is reclaimed by <a href="http://msdn2.microsoft.com/en-us/library/a0fwz4wc" target="_blank">GC</a>.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_Initialize">Initialize</a></td><td>
Initializes the replication provider.
 (Overrides <a href="M_GSF_Adapters_Adapter_Initialize">Adapter.Initialize()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_LoadSettings">LoadSettings</a></td><td>
Loads saved replication provider settings from the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Adapters_Adapter_LoadSettings">Adapter.LoadSettings()</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnDisposed">OnDisposed</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_Disposed">Disposed</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnExecutionException">OnExecutionException</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_ExecutionException">ExecutionException</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_OnReplicationComplete">OnReplicationComplete</a></td><td>
Raises the <a href="E_GSF_Historian_Replication_ReplicationProviderBase_ReplicationComplete">ReplicationComplete</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_OnReplicationException">OnReplicationException</a></td><td>
Raises the <a href="E_GSF_Historian_Replication_ReplicationProviderBase_ReplicationException">ReplicationException</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_OnReplicationProgress">OnReplicationProgress</a></td><td>
Raises the <a href="E_GSF_Historian_Replication_ReplicationProviderBase_ReplicationProgress">ReplicationProgress</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_OnReplicationStart">OnReplicationStart</a></td><td>
Raises the <a href="E_GSF_Historian_Replication_ReplicationProviderBase_ReplicationStart">ReplicationStart</a> event.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Adapters_Adapter_OnStatusUpdate">OnStatusUpdate</a></td><td>
Raises the <a href="E_GSF_Adapters_Adapter_StatusUpdate">StatusUpdate</a> event.
 (Inherited from <a href="T_GSF_Adapters_Adapter">Adapter</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_Replicate">Replicate</a></td><td>
Replicates the <a href="T_GSF_Historian_IArchive">IArchive</a>.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_ReplicateArchive">ReplicateArchive</a></td><td>
When overridden in a derived class, replicates the <a href="T_GSF_Historian_IArchive">IArchive</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Historian_Replication_ReplicationProviderBase_SaveSettings">SaveSettings</a></td><td>
Saves replication provider settings to the config file if the <a href="P_GSF_Adapters_Adapter_PersistSettings">PersistSettings</a> property is set to true.
 (Overrides <a href="M_GSF_Adapters_Adapter_SaveSettings">Adapter.SaveSettings()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#replicationproviderbase-methods">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#replicationproviderbase-methods">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Historian_Replication_ReplicationProviderBase">ReplicationProviderBase Class</a><br /><a href="N_GSF_Historian_Replication">GSF.Historian.Replication Namespace</a><br />