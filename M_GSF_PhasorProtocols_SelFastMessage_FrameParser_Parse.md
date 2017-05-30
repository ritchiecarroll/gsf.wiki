# FrameParser.Parse Method (SourceChannel, Byte[], Int32, Int32)
 

Queues a sequence of bytes, from the specified data source, onto the stream for parsing.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void Parse(
	<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a> source,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
)
```

**VB**<br />
``` VB
Public Overrides Sub Parse ( 
	source As <a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	offset As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	count As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
virtual void Parse(
	<a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a> source, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> offset, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> count
) override
```

**F#**<br />
``` F#
abstract Parse : 
        source : <a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
override Parse : 
        source : <a href="T_GSF_PhasorProtocols_SourceChannel">SourceChannel</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        offset : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        count : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Parse(source, buffer, offset, count);
```


#### Parameters
&nbsp;<dl><dt>source</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SourceChannel">GSF.PhasorProtocols.SourceChannel</a><br />Identifier of the data source.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />An array of bytes. This method copies count bytes from buffer to the queue.</dd><dt>offset</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The zero-based byte offset in buffer at which to begin copying bytes to the current stream.</dd><dt>count</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The number of bytes to be written to the current stream.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser Class</a><br /><a href="Overload_GSF_PhasorProtocols_SelFastMessage_FrameParser_Parse">Parse Overload</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />