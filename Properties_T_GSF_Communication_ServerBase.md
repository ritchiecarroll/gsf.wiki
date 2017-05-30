# ServerBase Properties
 

The <a href="T_GSF_Communication_ServerBase">ServerBase</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ClientIDs">ClientIDs</a></td><td>
Gets the IDs of clients connected to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ConfigurationString">ConfigurationString</a></td><td>
Gets or sets the data required by the server to initialize.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_Communication_ServerState">ServerState</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the server is currently enabled.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ServerBase_Initialized">Initialized</a></td><td>
Gets a boolean value that indicates whether the server has been initialized.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_MaxClientConnections">MaxClientConnections</a></td><td>
Gets or sets the maximum number of clients that can connect to the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Name">Name</a></td><td>
Gets the unique identifier of the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the server settings are to be saved to the config file.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ServerBase_ReadIndicies">ReadIndicies</a></td><td>
Gets current read indices for received data buffers incremented at each <a href="M_GSF_Communication_ServerBase_Read">Read(Guid, Byte[], Int32, Int32)</a> call.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ReceiveBufferSize">ReceiveBufferSize</a></td><td>
Gets or sets the size of the buffer used by the server for receiving data from the clients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_RunTime">RunTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> for which the server has been running.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_SendBufferSize">SendBufferSize</a></td><td>
Gets or sets the size of the buffer used by the server for sending data to the clients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_ServerID">ServerID</a></td><td>
Gets the server's ID.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the server settings are to be saved to the config file if the <a href="P_GSF_Communication_ServerBase_PersistSettings">PersistSettings</a> property is set to true.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_Status">Status</a></td><td>
Gets the descriptive status of the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_TextEncoding">TextEncoding</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the connected clients.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ServerBase_TransportProtocol">TransportProtocol</a></td><td>
Gets the <a href="P_GSF_Communication_ServerBase_TransportProtocol">TransportProtocol</a> used by the server for the transportation of data with the clients.</td></tr></table>&nbsp;
<a href="#serverbase-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Communication_ServerBase">ServerBase Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />