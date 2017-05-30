# TransportProvider(*T*).SendBuffer Property 
 

Gets buffer used for sending data.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] SendBuffer { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property SendBuffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
	Get
```

**C++**<br />
``` C++
public:
property array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ SendBuffer {
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ get ();
}
```

**F#**<br />
``` F#
member SendBuffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] with get

```

**JavaScript**<br />
``` JavaScript
function get_SendBuffer();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]

## Remarks
Use <a href="M_GSF_Communication_TransportProvider_1_SetSendBuffer">SetSendBuffer(Int32)</a> to reset and/or establish send buffer size.

## See Also


#### Reference
<a href="T_GSF_Communication_TransportProvider_1">TransportProvider(T) Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />