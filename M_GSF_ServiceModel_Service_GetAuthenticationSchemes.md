# Service.GetAuthenticationSchemes Method 
 

Gets the security setting of the hosting environment (For example: IIS web site or virtual directory).

**Namespace:**&nbsp;<a href="N_GSF_ServiceModel">GSF.ServiceModel</a><br />**Assembly:**&nbsp;GSF.ServiceModel (in GSF.ServiceModel.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/8d26kfae" target="_blank">AuthenticationSchemes</a> GetAuthenticationSchemes(
	<a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> baseAddress
)
```

**VB**<br />
``` VB
Public Shared Function GetAuthenticationSchemes ( 
	baseAddress As <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/8d26kfae" target="_blank">AuthenticationSchemes</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/8d26kfae" target="_blank">AuthenticationSchemes</a> GetAuthenticationSchemes(
	<a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a>^ baseAddress
)
```

**F#**<br />
``` F#
static member GetAuthenticationSchemes : 
        baseAddress : <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">Uri</a> -> <a href="http://msdn2.microsoft.com/en-us/library/8d26kfae" target="_blank">AuthenticationSchemes</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.ServiceModel.Service.GetAuthenticationSchemes = function(baseAddress);
```


#### Parameters
&nbsp;<dl><dt>baseAddress</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/txt7706a" target="_blank">System.Uri</a><br />\[Missing <param name="baseAddress"/> documentation for "M:GSF.ServiceModel.Service.GetAuthenticationSchemes(System.Uri)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/8d26kfae" target="_blank">AuthenticationSchemes</a><br />\[Missing <returns> documentation for "M:GSF.ServiceModel.Service.GetAuthenticationSchemes(System.Uri)"\]

## See Also


#### Reference
<a href="T_GSF_ServiceModel_Service">Service Class</a><br /><a href="N_GSF_ServiceModel">GSF.ServiceModel Namespace</a><br />