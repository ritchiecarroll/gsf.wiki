# SecureDataServiceHostFactory.CreateServiceHost Method (Type, Uri[])
 

Creates a new <a href="http://msdn2.microsoft.com/en-us/library/cc646690" target="_blank">DataServiceHost</a> from the URI.

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected override <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> CreateServiceHost(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> serviceType,
	<a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>[] baseAddresses
)
```

**VB**<br />
``` VB
Protected Overrides Function CreateServiceHost ( 
	serviceType As <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>,
	baseAddresses As <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>()
) As <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a>
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a>^ CreateServiceHost(
	<a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a>^ serviceType, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>^>^ baseAddresses
) override
```

**F#**<br />
``` F#
abstract CreateServiceHost : 
        serviceType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        baseAddresses : <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> 
override CreateServiceHost : 
        serviceType : <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> * 
        baseAddresses : <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>[] -> <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a> 
```

**JavaScript**<br />
``` JavaScript
function CreateServiceHost(serviceType, baseAddresses);
```


#### Parameters
&nbsp;<dl><dt>serviceType</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">System.Type</a><br />Specifies the type of WCF service to host.</dd><dt>baseAddresses</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a>[]<br />An array of base addresses for the service.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ms554652" target="_blank">ServiceHost</a><br />New <a href="http://msdn2.microsoft.com/en-us/library/cc646690" target="_blank">DataServiceHost</a>.

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Activation_SecureDataServiceHostFactory">SecureDataServiceHostFactory Class</a><br /><a href="Overload_GSF_ServiceModel_Activation_SecureDataServiceHostFactory_CreateServiceHost">CreateServiceHost Overload</a><br /><a href="N_GSF_ServiceModel_Activation">GSF.ServiceModel.Activation Namespace</a><br />