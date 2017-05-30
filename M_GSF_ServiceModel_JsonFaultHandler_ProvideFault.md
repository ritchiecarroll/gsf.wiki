# JsonFaultHandler.ProvideFault Method 
 

Enables the creation of a custom <a href="http://msdn2.microsoft.com/en-us/library/ms576192" target="_blank">FaultException</a> that is returned from an exception in the course of a service method.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ProvideFault(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> error,
	<a href="http://msdn2.microsoft.com/en-us/library/ms405946" target="_blank">MessageVersion</a> version,
	ref <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> fault
)
```

**VB**<br />
``` VB
Public Sub ProvideFault ( 
	error As <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>,
	version As <a href="http://msdn2.microsoft.com/en-us/library/ms405946" target="_blank">MessageVersion</a>,
	ByRef fault As <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a>
)
```

**C++**<br />
``` C++
public:
virtual void ProvideFault(
	<a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a>^ error, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms405946" target="_blank">MessageVersion</a>^ version, 
	<a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a>^% fault
) sealed
```

**F#**<br />
``` F#
abstract ProvideFault : 
        error : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> * 
        version : <a href="http://msdn2.microsoft.com/en-us/library/ms405946" target="_blank">MessageVersion</a> * 
        fault : <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> byref -> unit 
override ProvideFault : 
        error : <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> * 
        version : <a href="http://msdn2.microsoft.com/en-us/library/ms405946" target="_blank">MessageVersion</a> * 
        fault : <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> byref -> unit 
```

**JavaScript**<br />
``` JavaScript
function ProvideFault(error, version, fault);
```


#### Parameters
&nbsp;<dl><dt>error</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">System.Exception</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/c18k6c59" target="_blank">Exception</a> object thrown in the course of the service operation.</dd><dt>version</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms405946" target="_blank">System.ServiceModel.Channels.MessageVersion</a><br />The SOAP version of the message.</dd><dt>fault</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">System.ServiceModel.Channels.Message</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/ms405907" target="_blank">Message</a> object that is returned to the client, or service, in the duplex case.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/aa345186" target="_blank">IErrorHandler.ProvideFault(Exception, MessageVersion, Message)</a><br />

## See Also


#### Reference
<a href="T_GSF_ServiceModel_JsonFaultHandler">JsonFaultHandler Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />