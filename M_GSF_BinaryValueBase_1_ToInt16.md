# BinaryValueBase(*TEndianOrder*).ToInt16 Method 
 

Returns a 16-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> ToInt16()
```

**VB**<br />
``` VB
Public Function ToInt16 As <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Short</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">short</a> ToInt16()
```

**F#**<br />
``` F#
member ToInt16 : unit -> <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">int16</a> 

```

**JavaScript**<br />
``` JavaScript
function ToInt16();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e07e6fds" target="_blank">Int16</a><br />A 16-bit signed integer, accounting for <a href="T_GSF_EndianOrder">EndianOrder</a>, converted from the <a href="P_GSF_BinaryValueBase_1_Buffer">Buffer</a>.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Binary value buffer is too small to represent requested type.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_BinaryValueBase_1">BinaryValueBase(TEndianOrder) Class</a><br /><a href="N_GSF">GSF Namespace</a><br />