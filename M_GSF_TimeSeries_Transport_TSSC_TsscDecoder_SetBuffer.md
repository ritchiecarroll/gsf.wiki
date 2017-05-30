# TsscDecoder.SetBuffer Method 
 

Sets the internal buffer to read data from.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void SetBuffer(
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] data,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startingPosition,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub SetBuffer ( 
	data As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startingPosition As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void SetBuffer(
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ data, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startingPosition, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
member SetBuffer : 
        data : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startingPosition : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function SetBuffer(data, startingPosition, length);
```


#### Parameters
&nbsp;<dl><dt>data</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />\[Missing <param name="data"/> documentation for "M:GSF.TimeSeries.Transport.TSSC.TsscDecoder.SetBuffer(System.Byte[],System.Int32,System.Int32)"\]</dd><dt>startingPosition</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="startingPosition"/> documentation for "M:GSF.TimeSeries.Transport.TSSC.TsscDecoder.SetBuffer(System.Byte[],System.Int32,System.Int32)"\]</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="length"/> documentation for "M:GSF.TimeSeries.Transport.TSSC.TsscDecoder.SetBuffer(System.Byte[],System.Int32,System.Int32)"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_TSSC_TsscDecoder">TsscDecoder Class</a><br /><a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC Namespace</a><br />