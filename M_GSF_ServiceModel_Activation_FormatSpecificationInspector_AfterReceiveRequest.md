# FormatSpecificationInspector.AfterReceiveRequest Method 
 

Called after an inbound message has been received but before the message is dispatched to the intended operation.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> AfterReceiveRequest(
	ref <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> request,
	<a href="http://msdn2.microsoft.com/en-us/library/ms586684" target="_blank">IClientChannel</a> channel,
	<a href="http://msdn2.microsoft.com/en-us/library/ms586707" target="_blank">InstanceContext</a> instanceContext
)
```

**VB**<br />
``` VB
Public Function AfterReceiveRequest ( 
	ByRef request As <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a>,
	channel As <a href="http://msdn2.microsoft.com/en-us/library/ms586684" target="_blank">IClientChannel</a>,
	instanceContext As <a href="http://msdn2.microsoft.com/en-us/library/ms586707" target="_blank">InstanceContext</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ AfterReceiveRequest(
	<a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a>^% request, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms586684" target="_blank">IClientChannel</a>^ channel, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms586707" target="_blank">InstanceContext</a>^ instanceContext
) sealed
```

**F#**<br />
``` F#
abstract AfterReceiveRequest : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> byref * 
        channel : <a href="http://msdn2.microsoft.com/en-us/library/ms586684" target="_blank">IClientChannel</a> * 
        instanceContext : <a href="http://msdn2.microsoft.com/en-us/library/ms586707" target="_blank">InstanceContext</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
override AfterReceiveRequest : 
        request : <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> byref * 
        channel : <a href="http://msdn2.microsoft.com/en-us/library/ms586684" target="_blank">IClientChannel</a> * 
        instanceContext : <a href="http://msdn2.microsoft.com/en-us/library/ms586707" target="_blank">InstanceContext</a> -> <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> 
```

**JavaScript**<br />
``` JavaScript
function AfterReceiveRequest(request, channel, instanceContext);
```


#### Parameters
&nbsp;<dl><dt>request</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">System.ServiceModel.Channels.Message</a><br />The request message.</dd><dt>channel</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms586684" target="_blank">System.ServiceModel.IClientChannel</a><br />The incoming channel.</dd><dt>instanceContext</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms586707" target="_blank">System.ServiceModel.InstanceContext</a><br />The current service instance.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a><br />The object used to correlate state. This object is passed back in the <a href="M_GSF_ServiceModel_Activation_FormatSpecificationInspector_BeforeSendReply">BeforeSendReply(Message, Object)</a> method.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms587072" target="_blank">IDispatchMessageInspector.AfterReceiveRequest(Message, IClientChannel, InstanceContext)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_FormatSpecificationInspector">FormatSpecificationInspector Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />