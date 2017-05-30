# PacketType11.Process Method 
 

Processes <a href="T_GSF_Historian_Packets_PacketType11">PacketType11</a>.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]> Process()
```

**VB**<br />
``` VB
Protected Overridable Function Process As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>())
```

**C++**<br />
``` C++
protected:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^>^ Process()
```

**F#**<br />
``` F#
abstract Process : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]> 
override Process : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[]> 
```

**JavaScript**<br />
``` JavaScript
function Process();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>[])<br />An <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable(T)</a> object containing the binary images of <a href="P_GSF_Historian_Files_StateRecord_Summary">Summary</a> for the <a href="P_GSF_Historian_Packets_QueryPacketBase_RequestIDs">RequestIDs</a>.

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketType11">PacketType11 Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />