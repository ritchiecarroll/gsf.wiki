# SynchronizedSubscriptionInfo Properties
 

The <a href="T_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo">SynchronizedSubscriptionInfo</a> type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_AllowPreemptivePublishing">AllowPreemptivePublishing</a></td><td>
Gets or sets the flag that determines whether frames should be published as soon as the data is available. If false, frames will be published when their timestamp expires `(realTime > timestamp + lagTime)`.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_AllowSortsByArrival">AllowSortsByArrival</a></td><td>
Gets or sets the flag that determines whether to allow measurement sorting based on the measurement's time of arrival, if its timestamp is unreasonable.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ConstraintParameters">ConstraintParameters</a></td><td>
Gets or sets the additional constraint parameters supplied to temporal adapters in a temporal session.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_DataChannelLocalPort">DataChannelLocalPort</a></td><td>
Gets or sets the port number that the UDP data channel binds to. This value is only used when the subscriber requests a separate UDP data channel.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_DownsamplingMethod">DownsamplingMethod</a></td><td>
Gets or sets the down-sampling method used when the frame rate of the subscription is lower than the frame rate of the measurement's source.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ExtraConnectionStringParameters">ExtraConnectionStringParameters</a></td><td>
Gets or sets the additional connection string parameters to be applied to the connection string sent to the publisher during subscription.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_FilterExpression">FilterExpression</a></td><td>
Gets or sets the filter expression used to define which measurements are being requested by the subscriber.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_FramesPerSecond">FramesPerSecond</a></td><td>
Gets or sets the frame rate of the subscription in frames per second.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_IgnoreBadTimestamps">IgnoreBadTimestamps</a></td><td>
Gets or sets the flag that determines whether to ignore bad timestamps when sorting measurements.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_LagTime">LagTime</a></td><td>
Gets or sets the allowed past time deviation tolerance in seconds (can be sub-second).
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_LeadTime">LeadTime</a></td><td>
Gets or sets the allowed future time deviation tolerance, in seconds (can be sub-second).
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the processing interval requested by the subscriber. A value of `-1` indicates the default processing interval. A value of `0` indicates data will be processed as fast as possible.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_RemotelySynchronized">RemotelySynchronized</a></td><td>
Gets or sets the flag that determines whether this subscription is remotely synchronized or locally synchronized.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_RequestNaNValueFilter">RequestNaNValueFilter</a></td><td>
Gets or sets the flag that determines whether to request that measurements sent to the subscriber should be filtered by the publisher prior to sending them.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StartTime">StartTime</a></td><td>
Gets or sets the start time of the requested temporal session for streaming historic data.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StopTime">StopTime</a></td><td>
Gets or sets the stop time of the requested temporal session for streaming historic data.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo_TimeResolution">TimeResolution</a></td><td>
Gets or sets the maximum time resolution, in ticks, to use when sorting measurements by timestamps into their proper destination frame.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UdpDataChannel">UdpDataChannel</a></td><td>
Gets or sets the flag that determines whether the subscriber is requesting its data over a separate UDP data channel.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseCompactMeasurementFormat">UseCompactMeasurementFormat</a></td><td>
Gets or sets the flag that determines whether to use the compact measurement format or the full measurement format for transmitting measurements to the subscriber.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a></td><td>
Gets or sets the flag that determines whether the server's local clock is used as real-time. If false, the timestamps of the measurements will be used as real-time.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseMillisecondResolution">UseMillisecondResolution</a></td><td>
Gets or sets the flag that determines whether measurement timestamps use millisecond resolution. If false, they will use <a href="T_GSF_Ticks">Ticks</a> resolution.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr></table>&nbsp;
<a href="#synchronizedsubscriptioninfo-properties">Back to Top</a>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo">SynchronizedSubscriptionInfo Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />