# UnsynchronizedSubscriptionInfo Properties
 

The <a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">UnsynchronizedSubscriptionInfo</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ConstraintParameters">ConstraintParameters</a></td><td>
Gets or sets the additional constraint parameters supplied to temporal adapters in a temporal session.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_DataChannelLocalPort">DataChannelLocalPort</a></td><td>
Gets or sets the port number that the UDP data channel binds to. This value is only used when the subscriber requests a separate UDP data channel.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ExtraConnectionStringParameters">ExtraConnectionStringParameters</a></td><td>
Gets or sets the additional connection string parameters to be applied to the connection string sent to the publisher during subscription.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_FilterExpression">FilterExpression</a></td><td>
Gets or sets the filter expression used to define which measurements are being requested by the subscriber.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo_IncludeTime">IncludeTime</a></td><td>
Gets or sets the flag that determines whether timestamps are included in the data sent from the publisher. This value is ignored if the data is remotely synchronized.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_LagTime">LagTime</a></td><td>
Gets or sets the allowed past time deviation tolerance in seconds (can be sub-second).
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_LeadTime">LeadTime</a></td><td>
Gets or sets the allowed future time deviation tolerance, in seconds (can be sub-second).
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the processing interval requested by the subscriber. A value of `-1` indicates the default processing interval. A value of `0` indicates data will be processed as fast as possible.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo_PublishInterval">PublishInterval</a></td><td>
Gets or sets the interval at which data should be published when using a throttled subscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_RequestNaNValueFilter">RequestNaNValueFilter</a></td><td>
Gets or sets the flag that determines whether to request that measurements sent to the subscriber should be filtered by the publisher prior to sending them.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StartTime">StartTime</a></td><td>
Gets or sets the start time of the requested temporal session for streaming historic data.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StopTime">StopTime</a></td><td>
Gets or sets the stop time of the requested temporal session for streaming historic data.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo_Throttled">Throttled</a></td><td>
Gets or sets the flag that determines whether to request that the subscription be throttled.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UdpDataChannel">UdpDataChannel</a></td><td>
Gets or sets the flag that determines whether the subscriber is requesting its data over a separate UDP data channel.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseCompactMeasurementFormat">UseCompactMeasurementFormat</a></td><td>
Gets or sets the flag that determines whether to use the compact measurement format or the full measurement format for transmitting measurements to the subscriber.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a></td><td>
Gets or sets the flag that determines whether the server's local clock is used as real-time. If false, the timestamps of the measurements will be used as real-time.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseMillisecondResolution">UseMillisecondResolution</a></td><td>
Gets or sets the flag that determines whether measurement timestamps use millisecond resolution. If false, they will use <a href="T_GSF_Ticks">Ticks</a> resolution.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr></table>&nbsp;
<a href="#unsynchronizedsubscriptioninfo-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">UnsynchronizedSubscriptionInfo Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />