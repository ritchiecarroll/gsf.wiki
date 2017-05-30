# Transport.GetInterfaceIPStack Method 
 

Derives the desired <a href="T_GSF_Communication_IPStack">IPStack</a> from the "interface" setting in the connection string key/value pairs.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_Communication_IPStack">IPStack</a> GetInterfaceIPStack(
	<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> connectionStringEntries
)
```

**VB**<br />
``` VB
Public Shared Function GetInterfaceIPStack ( 
	connectionStringEntries As <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)
) As <a href="T_GSF_Communication_IPStack">IPStack</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_Communication_IPStack">IPStack</a> GetInterfaceIPStack(
	<a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^>^ connectionStringEntries
)
```

**F#**<br />
``` F#
static member GetInterfaceIPStack : 
        connectionStringEntries : <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">Dictionary</a><<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>> -> <a href="T_GSF_Communication_IPStack">IPStack</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Transport.GetInterfaceIPStack = function(connectionStringEntries);
```


#### Parameters
&nbsp;<dl><dt>connectionStringEntries</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/xfhwa508" target="_blank">System.Collections.Generic.Dictionary</a>(<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>, <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>)<br />Connection string key/value pairs.</dd></dl>

#### Return Value
Type: <a href="T_GSF_Communication_IPStack">IPStack</a><br />Desired <a href="T_GSF_Communication_IPStack">IPStack</a> based on "interface" setting.

## Remarks
The "interface" setting will be added to the *connectionStringEntries* if it doesn't exist, in this case return value will be <a href="T_GSF_Communication_IPStack">Default</a>.

## See Also


#### Reference
<a href="T_GSF_Communication_Transport">Transport Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />