# Word.MakeDoubleWord Method 
 

Makes an unsigned double-word (UInt32) from two unsigned words (UInt16).

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> MakeDoubleWord(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> high,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> low
)
```

**VB**<br />
``` VB
Public Shared Function MakeDoubleWord ( 
	high As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>,
	low As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>
```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> MakeDoubleWord(
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> high, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> low
)
```

**F#**<br />
``` F#
static member MakeDoubleWord : 
        high : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        low : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> -> <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Word.MakeDoubleWord = function(high, low);
```


#### Parameters
&nbsp;<dl><dt>high</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />High word.</dd><dt>low</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />Low word.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInt32</a><br />An unsigned 32-bit double-word made from the two specified unsigned 16-bit words.

## See Also


#### Reference
<a href="T_GSF_Word">Word Class</a><br /><a href="N_GSF">GSF Namespace</a><br />