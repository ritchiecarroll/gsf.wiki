# ServiceBusSecurityPolicy.GetResourceName Method 
 

Gets the name of resource being accessed.

**Namespace:**&nbsp;<a href="N_GSF_ServiceBus">GSF.ServiceBus</a><br />**Assembly:**&nbsp;GSF.ServiceBus (in GSF.ServiceBus.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> GetResourceName()
```

**VB**<br />
``` VB
Protected Overrides Function GetResourceName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ GetResourceName() override
```

**F#**<br />
``` F#
abstract GetResourceName : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
override GetResourceName : unit -> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
```

**JavaScript**<br />
``` JavaScript
function GetResourceName();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br /><a href="T_GSF_ServiceBus_Message">Message</a>.<a href="F_GSF_ServiceBus_Message_Name">Name</a> property value for <a href="M_GSF_ServiceBus_ServiceBusService_Publish">Publish(Message)</a> operations, otherwise <a href="http://msdn2.microsoft.com/en-us/library/ms405698" target="_blank">Action</a> property value for all other operations.

## See Also


#### Reference
<a href="T_GSF_ServiceBus_ServiceBusSecurityPolicy">ServiceBusSecurityPolicy Class</a><br /><a href="N_GSF_ServiceBus">GSF.ServiceBus Namespace</a><br />