# SynchronizedSubscriptionInfo Class
 

Configuration object for synchronized data subscriptions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">GSF.TimeSeries.Transport.SubscriptionInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;GSF.TimeSeries.Transport.SynchronizedSubscriptionInfo<br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public sealed class SynchronizedSubscriptionInfo : <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>
```

**VB**<br />
``` VB
Public NotInheritable Class SynchronizedSubscriptionInfo
	Inherits <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>
```

**C++**<br />
``` C++
public ref class SynchronizedSubscriptionInfo sealed : public <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>
```

**F#**<br />
``` F#
[<SealedAttribute>]
type SynchronizedSubscriptionInfo =  
    class
        inherit <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SynchronizedSubscriptionInfo = function();

Type.createClass(
	'GSF.TimeSeries.Transport.SynchronizedSubscriptionInfo',
	<a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">GSF.TimeSeries.Transport.SubscriptionInfo</a>);
```

The SynchronizedSubscriptionInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo__ctor">SynchronizedSubscriptionInfo</a></td><td>
Creates a new instance of the SynchronizedSubscriptionInfo class.</td></tr></table>&nbsp;
<a href="#synchronizedsubscriptioninfo-class">Back to Top</a>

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
<a href="#synchronizedsubscriptioninfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SubscriptionInfo_Copy">Copy</a></td><td>
Creates a shallow copy of this <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a> object.
 (Inherited from <a href="T_GSF_TimeSeries_Transport_SubscriptionInfo">SubscriptionInfo</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#synchronizedsubscriptioninfo-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#synchronizedsubscriptioninfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />