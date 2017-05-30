# TlsClient Properties
 

The <a href="T_GSF_Communication_TlsClient">TlsClient</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_AllowDualStackSocket">AllowDualStackSocket</a></td><td>
Gets or sets a boolean value that determines if dual-mode socket is allowed when endpoint address is IPv6.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_Certificate">Certificate</a></td><td>
Gets or sets the local certificate selected by the default <a href="P_GSF_Communication_TlsClient_LocalCertificateSelectionCallback">LocalCertificateSelectionCallback</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_CertificateChecker">CertificateChecker</a></td><td>
Gets or sets the certificate checker used to validate remote certificates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_CertificateFile">CertificateFile</a></td><td>
Gets or sets the path to the certificate used for authentication.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_CheckCertificateRevocation">CheckCertificateRevocation</a></td><td>
Gets or sets a boolean value that determines whether the certificate revocation list is checked during authentication.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_Client">Client</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/attbb8f5" target="_blank">Socket</a> object for the <a href="T_GSF_Communication_TlsClient">TlsClient</a>.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_ClientCertificates">ClientCertificates</a></td><td>
Gets the collection of X509 certificates for this client.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_ConnectionString">ConnectionString</a></td><td>
Gets or sets the data required by the client to connect to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_ConnectionTime">ConnectionTime</a></td><td>
Gets the <a href="T_GSF_Units_Time">Time</a> for which the client has been connected to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_CurrentState">CurrentState</a></td><td>
Gets the current <a href="T_GSF_Communication_ClientState">ClientState</a>.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Enabled">Enabled</a></td><td>
Gets or sets a boolean value that indicates whether the client is currently enabled.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_EnabledSslProtocols">EnabledSslProtocols</a></td><td>
Gets or sets a set of flags which determine the enabled <a href="http://msdn2.microsoft.com/en-us/library/ms147939" target="_blank">SslProtocols</a>.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_IgnoreInvalidCredentials">IgnoreInvalidCredentials</a></td><td>
Gets or sets a boolean value that indicates whether the server should ignore errors when the client's credentials are invalid.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_IntegratedSecurity">IntegratedSecurity</a></td><td>
Gets or sets a boolean value that indicates whether the current Windows account credentials are used for authentication.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_IsDisposed">IsDisposed</a></td><td>
Gets a flag that indicates whether the object has been disposed.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_LocalCertificateSelectionCallback">LocalCertificateSelectionCallback</a></td><td>
Gets or sets the callback used to select a local certificate.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_MaxConnectionAttempts">MaxConnectionAttempts</a></td><td>
Gets or sets the maximum number of times the client will attempt to connect to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_MaxSendQueueSize">MaxSendQueueSize</a></td><td>
Gets or sets the maximum size for the send queue before payloads are dumped from the queue.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Name">Name</a></td><td>
Gets the unique identifier of the client.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_NetworkCredential">NetworkCredential</a></td><td>
Gets or sets network credential that is used when <a href="P_GSF_Communication_TlsClient_IntegratedSecurity">IntegratedSecurity</a> is set to `true`.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_PayloadAware">PayloadAware</a></td><td>
Gets or sets a boolean value that indicates whether the payload boundaries are to be preserved during transmission.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_PayloadMarker">PayloadMarker</a></td><td>
Gets or sets the byte sequence used to mark the beginning of a payload in a <a href="P_GSF_Communication_TlsClient_PayloadAware">PayloadAware</a> transmission.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_PersistSettings">PersistSettings</a></td><td>
Gets or sets a boolean value that indicates whether the client settings are to be saved to the config file.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_ClientBase_ReadIndex">ReadIndex</a></td><td>
Gets or sets current read index for received data buffer incremented at each <a href="M_GSF_Communication_ClientBase_Read">Read(Byte[], Int32, Int32)</a> call.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_ReceiveBufferSize">ReceiveBufferSize</a></td><td>
Gets or sets the size of the buffer used by the client for receiving data from the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_RemoteCertificateValidationCallback">RemoteCertificateValidationCallback</a></td><td>
Gets or sets the callback used to verify remote certificates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_SendBufferSize">SendBufferSize</a></td><td>
Gets or sets the size of the buffer used by the client for sending data to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_ServerUri">ServerUri</a></td><td>
Gets the server URI of the <a href="T_GSF_Communication_TlsClient">TlsClient</a>.
 (Overrides <a href="P_GSF_Communication_ClientBase_ServerUri">ClientBase.ServerUri</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_SettingsCategory">SettingsCategory</a></td><td>
Gets or sets the category under which the client settings are to be saved to the config file if the <a href="P_GSF_Communication_ClientBase_PersistSettings">PersistSettings</a> property is set to true.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Statistics">Statistics</a></td><td>
Gets the <a href="T_GSF_Communication_TransportStatistics">TransportStatistics</a> for the client connection.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_Status">Status</a></td><td>
Gets the descriptive status of the client.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_TextEncoding">TextEncoding</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/86hf4sb8" target="_blank">Encoding</a> to be used for the text sent to the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="P_GSF_Communication_TlsClient_TrackStatistics">TrackStatistics</a></td><td>
Determines whether the base class should track statistics.
 (Overrides <a href="P_GSF_Communication_ClientBase_TrackStatistics">ClientBase.TrackStatistics</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_ClientBase_TransportProtocol">TransportProtocol</a></td><td>
Gets the <a href="P_GSF_Communication_ClientBase_TransportProtocol">TransportProtocol</a> used by the client for the transportation of data with the server.
 (Inherited from <a href="T_GSF_Communication_ClientBase">ClientBase</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_TrustedCertificatesPath">TrustedCertificatesPath</a></td><td>
Gets or sets the path to the directory containing the trusted certificates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_ValidChainFlags">ValidChainFlags</a></td><td>
Gets or sets the set of valid chain flags used when validating remote certificates.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Communication_TlsClient_ValidPolicyErrors">ValidPolicyErrors</a></td><td>
Gets or sets the set of valid policy errors when validating remote certificates.</td></tr></table>&nbsp;
<a href="#tlsclient-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_Communication_TlsClient">TlsClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />