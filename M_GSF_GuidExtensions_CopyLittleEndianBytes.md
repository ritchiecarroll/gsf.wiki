# GuidExtensions.CopyLittleEndianBytes Method (Guid, Byte)
 

Writes a Guid in Little Endian byte order.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CopyLittleEndianBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> guid,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>* buffer
)
```

**VB**<br />
``` VB

```

**C++**<br />
``` C++
public:
static <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> CopyLittleEndianBytes(
	<a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> guid, 
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>* buffer
)
```

**F#**<br />
``` F#

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>guid</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">System.Guid</a><br />the <a href="http://msdn2.microsoft.com/en-us/library/cey1zx63" target="_blank">Guid</a> to serialize</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>*<br />where to store the *guid*</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />\[Missing <returns> documentation for "M:GSF.GuidExtensions.CopyLittleEndianBytes(System.Guid,System.Byte*)"\]

## See Also


#### Reference
<a href="T_GSF_GuidExtensions">GuidExtensions Class</a><br /><a href="Overload_GSF_GuidExtensions_CopyLittleEndianBytes">CopyLittleEndianBytes Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />