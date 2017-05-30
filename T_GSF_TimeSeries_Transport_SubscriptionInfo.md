# SubscriptionInfo Class
 

Configuration object for data subscriptions.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.TimeSeries.Transport.SubscriptionInfo<br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Transport_SynchronizedSubscriptionInfo">GSF.TimeSeries.Transport.SynchronizedSubscriptionInfo</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="T_GSF_TimeSeries_Transport_UnsynchronizedSubscriptionInfo">GSF.TimeSeries.Transport.UnsynchronizedSubscriptionInfo</a><br />
**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract class SubscriptionInfo
```

**VB**<br />
``` VB
Public MustInherit Class SubscriptionInfo
```

**C++**<br />
``` C++
public ref class SubscriptionInfo abstract
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
type SubscriptionInfo =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.SubscriptionInfo = function();

Type.createClass(
	'GSF.TimeSeries.Transport.SubscriptionInfo');
```

The SubscriptionInfo type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_TimeSeries_Transport_SubscriptionInfo__ctor">SubscriptionInfo</a></td><td>
Creates a new instance of the SubscriptionInfo class.</td></tr></table>&nbsp;
<a href="#subscriptioninfo-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ConstraintParameters">ConstraintParameters</a></td><td>
Gets or sets the additional constraint parameters supplied to temporal adapters in a temporal session.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_DataChannelLocalPort">DataChannelLocalPort</a></td><td>
Gets or sets the port number that the UDP data channel binds to. This value is only used when the subscriber requests a separate UDP data channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ExtraConnectionStringParameters">ExtraConnectionStringParameters</a></td><td>
Gets or sets the additional connection string parameters to be applied to the connection string sent to the publisher during subscription.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_FilterExpression">FilterExpression</a></td><td>
Gets or sets the filter expression used to define which measurements are being requested by the subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_LagTime">LagTime</a></td><td>
Gets or sets the allowed past time deviation tolerance in seconds (can be sub-second).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_LeadTime">LeadTime</a></td><td>
Gets or sets the allowed future time deviation tolerance, in seconds (can be sub-second).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_ProcessingInterval">ProcessingInterval</a></td><td>
Gets or sets the processing interval requested by the subscriber. A value of `-1` indicates the default processing interval. A value of `0` indicates data will be processed as fast as possible.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_RequestNaNValueFilter">RequestNaNValueFilter</a></td><td>
Gets or sets the flag that determines whether to request that measurements sent to the subscriber should be filtered by the publisher prior to sending them.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StartTime">StartTime</a></td><td>
Gets or sets the start time of the requested temporal session for streaming historic data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_StopTime">StopTime</a></td><td>
Gets or sets the stop time of the requested temporal session for streaming historic data.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UdpDataChannel">UdpDataChannel</a></td><td>
Gets or sets the flag that determines whether the subscriber is requesting its data over a separate UDP data channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseCompactMeasurementFormat">UseCompactMeasurementFormat</a></td><td>
Gets or sets the flag that determines whether to use the compact measurement format or the full measurement format for transmitting measurements to the subscriber.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseLocalClockAsRealTime">UseLocalClockAsRealTime</a></td><td>
Gets or sets the flag that determines whether the server's local clock is used as real-time. If false, the timestamps of the measurements will be used as real-time.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_TimeSeries_Transport_SubscriptionInfo_UseMillisecondResolution">UseMillisecondResolution</a></td><td>
Gets or sets the flag that determines whether measurement timestamps use millisecond resolution. If false, they will use <a href="T_GSF_Ticks">Ticks</a> resolution.</td></tr></table>&nbsp;
<a href="#subscriptioninfo-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_TimeSeries_Transport_SubscriptionInfo_Copy">Copy</a></td><td>
Creates a shallow copy of this SubscriptionInfo object.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#subscriptioninfo-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#subscriptioninfo-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />