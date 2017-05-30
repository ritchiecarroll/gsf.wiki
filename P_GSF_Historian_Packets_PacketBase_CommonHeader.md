# PacketBase.CommonHeader Property 
 

Gets or sets the <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a> for the packet.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>> CommonHeader { get; set; }
```

**VB**<br />
``` VB
Public Property CommonHeader As <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>)
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>^ CommonHeader {
	<a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>^ get () sealed;
	void set (<a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a>>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract CommonHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>> with get, set
override CommonHeader : <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a><<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a>> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_CommonHeader();
function set_CommonHeader(value);
```


#### Property Value
Type: <a href="T_GSF_Parsing_ICommonHeader_1">ICommonHeader</a>(<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a>)

#### Implements
<a href="P_GSF_Parsing_ISupportFrameImage_1_CommonHeader">ISupportFrameImage(TTypeIdentifier).CommonHeader</a><br />

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketBase">PacketBase Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />