# Writer.WriteNextRecordAscii Method 
 

Writes next COMTRADE record in ASCII format.

**Namespace:**&nbsp;<a href="N_GSF_COMTRADE">GSF.COMTRADE</a><br />**Assembly:**&nbsp;GSF.COMTRADE (in GSF.COMTRADE.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void WriteNextRecordAscii(
	<a href="http://msdn2.microsoft.com/en-us/library/3ssew6tk" target="_blank">StreamWriter</a> output,
	<a href="T_GSF_COMTRADE_Schema">Schema</a> schema,
	<a href="T_GSF_Ticks">Ticks</a> timestamp,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>[] values,
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint</a> sample,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> injectFracSecValue = true,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> fracSecValue = 0
)
```

**VB**<br />
``` VB
Public Shared Sub WriteNextRecordAscii ( 
	output As <a href="http://msdn2.microsoft.com/en-us/library/3ssew6tk" target="_blank">StreamWriter</a>,
	schema As <a href="T_GSF_COMTRADE_Schema">Schema</a>,
	timestamp As <a href="T_GSF_Ticks">Ticks</a>,
	values As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>(),
	sample As <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">UInteger</a>,
	Optional injectFracSecValue As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional fracSecValue As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a> = 0
)
```

**C++**<br />
``` C++
public:
static void WriteNextRecordAscii(
	<a href="http://msdn2.microsoft.com/en-us/library/3ssew6tk" target="_blank">StreamWriter</a>^ output, 
	<a href="T_GSF_COMTRADE_Schema">Schema</a>^ schema, 
	<a href="T_GSF_Ticks">Ticks</a> timestamp, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a>>^ values, 
	<a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">unsigned int</a> sample, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> injectFracSecValue = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> fracSecValue = 0
)
```

**F#**<br />
``` F#
static member WriteNextRecordAscii : 
        output : <a href="http://msdn2.microsoft.com/en-us/library/3ssew6tk" target="_blank">StreamWriter</a> * 
        schema : <a href="T_GSF_COMTRADE_Schema">Schema</a> * 
        timestamp : <a href="T_GSF_Ticks">Ticks</a> * 
        values : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a>[] * 
        sample : <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">uint32</a> * 
        ?injectFracSecValue : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?fracSecValue : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> 
(* Defaults:
        let _injectFracSecValue = defaultArg injectFracSecValue true
        let _fracSecValue = defaultArg fracSecValue 0
*)
-> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.COMTRADE.Writer.WriteNextRecordAscii = function(output, schema, timestamp, values, sample, injectFracSecValue, fracSecValue);
```


#### Parameters
&nbsp;<dl><dt>output</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/3ssew6tk" target="_blank">System.IO.StreamWriter</a><br />Destination stream.</dd><dt>schema</dt><dd>Type: <a href="T_GSF_COMTRADE_Schema">GSF.COMTRADE.Schema</a><br />Source schema.</dd><dt>timestamp</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Record timestamp (implicitly castable as <a href="http://msdn2.microsoft.com/en-us/library/03ybds8y" target="_blank">DateTime</a>).</dd><dt>values</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a>[]<br />Values to write - 16-bit digitals should exist as a word in an individual double value, method will write out bits.</dd><dt>sample</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/ctys3981" target="_blank">System.UInt32</a><br />User incremented sample index.</dd><dt>injectFracSecValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if FRACSEC value should be automatically injected into stream as first digital - defaults to `true`.</dd><dt>fracSecValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />FRACSEC value to inject into output stream - defaults to 0x0000.</dd></dl>

## Remarks
This function is primarily intended to write COMTRADE ASCII data records based on synchrophasor data (see Annex H: Schema for Phasor Data 2150 Using the COMTRADE File Standard in IEEE C37.111-2010), it may be necessary to manually write records for other COMTRADE needs (e.g., non 16-bit digitals).

## See Also


#### Reference
<a href="T_GSF_COMTRADE_Writer">Writer Class</a><br /><a href="N_GSF_COMTRADE">GSF.COMTRADE Namespace</a><br />