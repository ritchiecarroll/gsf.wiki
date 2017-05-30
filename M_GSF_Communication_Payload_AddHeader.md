# Payload.AddHeader Method 
 

Adds header containing the *marker* to the payload in the *buffer* for "Payload-Aware" transmission.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void AddHeader(
	ref <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset,
	ref <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] marker
)
```

**VB**<br />
``` VB
Public Shared Sub AddHeader ( 
	ByRef buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	ByRef offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	ByRef length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	marker As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>()
)
```

**C++**<br />
``` C++
public:
static void AddHeader(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^% buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>% length, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ marker
)
```

**F#**<br />
``` F#
static member AddHeader : 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] byref * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> byref * 
        marker : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Communication.Payload.AddHeader = function(buffer, offset, length, marker);
```


#### Parameters
&nbsp;<dl><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The buffer containing the payload.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The offset in the *buffer* at which the payload starts.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The lenght of the payload in the *buffer* starting at the *offset*.</dd><dt>marker</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />The byte sequence used to mark the beginning of the payload in a "Payload-Aware" transmissions.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Communication_Payload">Payload Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />