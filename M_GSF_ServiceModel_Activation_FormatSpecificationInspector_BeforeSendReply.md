# FormatSpecificationInspector.BeforeSendReply Method 
 

Called after the operation has returned but before the reply message is sent.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void BeforeSendReply(
	ref <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> reply,
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> correlationState
)
```

**VB**<br />
``` VB
Public Sub BeforeSendReply ( 
	ByRef reply As <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a>,
	correlationState As <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>
)
```

**C++**<br />
``` C++
public:
virtual void BeforeSendReply(
	<a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a>^% reply, 
	<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^ correlationState
) sealed
```

**F#**<br />
``` F#
abstract BeforeSendReply : 
        reply : <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> byref * 
        correlationState : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
override BeforeSendReply : 
        reply : <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> byref * 
        correlationState : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function BeforeSendReply(reply, correlationState);
```


#### Parameters
&nbsp;<dl><dt>reply</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">System.ServiceModel.Channels.Message</a><br />The reply message. This value is null if the operation is one way.</dd><dt>correlationState</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />The correlation object returned from the <a href="M_GSF_ServiceModel_Activation_FormatSpecificationInspector_AfterReceiveRequest">AfterReceiveRequest(Message, IClientChannel, InstanceContext)</a> method.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms587074" target="_blank">IDispatchMessageInspector.BeforeSendReply(Message, Object)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_FormatSpecificationInspector">FormatSpecificationInspector Class</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />