# PacketCommonHeader Constructor 
 

Initializes a new instance of the <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a> class.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public PacketCommonHeader(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub New ( 
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
PacketCommonHeader(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
new : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> PacketCommonHeader
```

**JavaScript**<br />
``` JavaScript
GSF.Historian.Packets.PacketCommonHeader = function(buffer, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer containing binary image to be used for initializing <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a>.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />0-based starting index of initialization data in the *buffer*.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Valid number of bytes in *buffer* from *startIndex*.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Not enough *length* available to parse <a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader</a>.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketCommonHeader">PacketCommonHeader Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />