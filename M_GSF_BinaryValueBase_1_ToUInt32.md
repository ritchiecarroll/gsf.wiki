# BinaryValueBase(*TEndianOrder*).ToUInt32 Method 
 

Returns a 32-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> ToUInt32()
```

**VB**<br />
``` VB
Public Function ToUInt32 As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> ToUInt32()
```

**F#**<br />
``` F#
member ToUInt32 : unit -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
function ToUInt32();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />A 32-bit unsigned integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Binary value buffer is too small to represent requested type.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />