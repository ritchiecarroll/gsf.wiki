# ClientConnection Properties
 

The <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Authenticated">Authenticated</a></td><td>
Gets or sets authenticated state of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_CipherIndex">CipherIndex</a></td><td>
Gets current cipher index.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ClientID">ClientID</a></td><td>
Gets client ID of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ClientNotFoundExceptionOccurred">ClientNotFoundExceptionOccurred</a></td><td>
Gets or sets flag that indicates if the socket exception for "No client found for ID [Guid]" has been thrown.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_CommandChannel">CommandChannel</a></td><td>
Gets <a href="T_GSF_Communication_IServer">IServer</a> command channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ConnectionID">ConnectionID</a></td><td>
Gets the connection identification of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_DataChannel">DataChannel</a></td><td>
Gets or sets reference to <a href="T_GSF_Communication_UdpServer">UdpServer</a> data channel, attaching to or detaching from events as needed, associated with this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Encoding">Encoding</a></td><td>
Character encoding used to send messages to subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_IPAddress">IPAddress</a></td><td>
Gets the IP address of the remote client connection.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_IsConnected">IsConnected</a></td><td>
Gets connected state of the associated client socket.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_IsSubscribed">IsSubscribed</a></td><td>
Gets or sets IsSubscribed state.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_KeyIVs">KeyIVs</a></td><td>
Gets active and standby keys and initialization vectors.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_LastCipherKeyUpdateTime">LastCipherKeyUpdateTime</a></td><td>
Gets time of last cipher key update.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Name">Name</a></td><td>
Gets the subscriber name of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_OperationalModes">OperationalModes</a></td><td>
Gets or sets a set of flags that define ways in which the subscriber and publisher communicate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_PublishChannel">PublishChannel</a></td><td>
Gets <a href="T_GSF_Communication_IServer">IServer</a> publication channel - that is, data channel if defined otherwise command channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SharedSecret">SharedSecret</a></td><td>
Gets or sets shared secret used to lookup cipher keys only known to client and server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Status">Status</a></td><td>
Gets a formatted message describing the status of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberAcronym">SubscriberAcronym</a></td><td>
Gets or sets the subscriber acronym of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberID">SubscriberID</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> based subscriber ID of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberInfo">SubscriberInfo</a></td><td>
Gets or sets subscriber info for this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_SubscriberName">SubscriberName</a></td><td>
Gets or sets the subscriber name of this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_Subscription">Subscription</a></td><td>
Gets or sets subscription associated with this <a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_ClientConnection_ValidIPAddresses">ValidIPAddresses</a></td><td>
Gets or sets the list of valid IP addresses that this client can connect from.</td></tr></table>&nbsp;
<a href="#clientconnection-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_ClientConnection">ClientConnection Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />