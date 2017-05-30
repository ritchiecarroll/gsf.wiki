# PacketBase.ProcessHandler Property 
 

Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/y22acf51" target="_blank">Delegate</a> that processes the packet.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]>> ProcessHandler { get; set; }
```

**VB**<br />
``` VB
Public Property ProcessHandler As <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()))
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^>^>^ ProcessHandler {
	<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^>^>^ get () sealed;
	void set (<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^>^>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract ProcessHandler : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]>> with get, set
override ProcessHandler : <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]>> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ProcessHandler();
function set_ProcessHandler(value);
```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[]))

#### Implements
<a href="P_GSF_Historian_Packets_IPacket_ProcessHandler">IPacket.ProcessHandler</a><br />

## Remarks
<a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> returns an <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> object containing the binary data to be sent back to the packet sender.

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketBase">PacketBase Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />