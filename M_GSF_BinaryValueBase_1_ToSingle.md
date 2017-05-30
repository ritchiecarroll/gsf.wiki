# BinaryValueBase(*TEndianOrder*).ToSingle Method 
 

Returns a single-precision floating point number, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ToSingle()
```

**VB**<br />
``` VB
Public Function ToSingle As <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float</a> ToSingle()
```

**F#**<br />
``` F#
member ToSingle : unit -> <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">float32</a> 

```

**JavaScript**<br />
``` JavaScript
function ToSingle();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/3www918f" target="_blank">Single</a><br />A single-precision floating point number, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Binary value buffer is too small to represent requested type.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />