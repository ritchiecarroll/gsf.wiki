# Writer.CreateSchema Method 
 

Creates a new COMTRADE configuration <a href="T_GSF_COMTRADE_Schema">Schema</a>.

**Namespace:**&nbsp;<a href="N_GSF_COMTRADE">GSF.COMTRADE</a><br />**Assembly:**&nbsp;GSF.COMTRADE (in GSF.COMTRADE.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_COMTRADE_Schema">Schema</a> CreateSchema(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>> metadata,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> stationName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> deviceID,
	<a href="T_GSF_Ticks">Ticks</a> dataStartTime,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleCount,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isBinary = true,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> timeFactor = 1,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> samplingRate = 30,
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> nominalFrequency = 60,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeFracSecDefinition = true
)
```

**VB**<br />
``` VB
Public Shared Function CreateSchema ( 
	metadata As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>),
	stationName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	deviceID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	dataStartTime As <a href="T_GSF_Ticks">Ticks</a>,
	sampleCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional isBinary As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional timeFactor As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 1,
	Optional samplingRate As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 30,
	Optional nominalFrequency As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 60,
	Optional includeFracSecDefinition As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="T_GSF_COMTRADE_Schema">Schema</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_COMTRADE_Schema">Schema</a>^ CreateSchema(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>>^ metadata, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ stationName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ deviceID, 
	<a href="T_GSF_Ticks">Ticks</a> dataStartTime, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> sampleCount, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> isBinary = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> timeFactor = 1, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> samplingRate = 30, 
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> nominalFrequency = 60, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> includeFracSecDefinition = true
)
```

**F#**<br />
``` F#
static member CreateSchema : 
        metadata : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>> * 
        stationName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        deviceID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        dataStartTime : <a href="T_GSF_Ticks">Ticks</a> * 
        sampleCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?isBinary : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?timeFactor : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?samplingRate : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?nominalFrequency : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?includeFracSecDefinition : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _isBinary = defaultArg isBinary true
        let _timeFactor = defaultArg timeFactor 1
        let _samplingRate = defaultArg samplingRate 30
        let _nominalFrequency = defaultArg nominalFrequency 60
        let _includeFracSecDefinition = defaultArg includeFracSecDefinition true
*)
-> <a href="T_GSF_COMTRADE_Schema">Schema</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.COMTRADE.Writer.CreateSchema = function(metadata, stationName, deviceID, dataStartTime, sampleCount, isBinary, timeFactor, samplingRate, nominalFrequency, includeFracSecDefinition);
```


#### Parameters
&nbsp;<dl><dt>metadata</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a>)<br />Schema <a href="T_GSF_COMTRADE_ChannelMetadata">ChannelMetadata</a> records.</dd><dt>stationName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Station name for the schema.</dd><dt>deviceID</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Device ID for the schema.</dd><dt>dataStartTime</dt><dd>Type: <a href="T_GSF_Ticks">GSF.Ticks</a><br />Data start time.</dd><dt>sampleCount</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Total data samples (i.e., total number of rows).</dd><dt>isBinary (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if data file should be binary or ASCII - defaults to `true` for binary.</dd><dt>timeFactor (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Time factor to use in schema - defaults to 1000.</dd><dt>samplingRate (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Desired sampling rate - defaults to 33.3333Hz.</dd><dt>nominalFrequency (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />Nominal frequency - defaults to 60Hz.</dd><dt>includeFracSecDefinition (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if the FRACSEC word digital definitions should be included - defaults to `true`.</dd></dl>

#### Return Value
Type: <a href="T_GSF_COMTRADE_Schema">Schema</a><br />New COMTRADE configuration <a href="T_GSF_COMTRADE_Schema">Schema</a>.

## Remarks
This function is primarily intended to create a configuration based on synchrophasor data (see Annex H: Schema for Phasor Data 2150 Using the COMTRADE File Standard in IEEE C37.111-2010), it may be necessary to manually create a schema object for other COMTRADE needs. You can call the <a href="P_GSF_COMTRADE_Schema_FileImage">FileImage</a> property to return a string that that can be written to a file that will be the contents of the configuration file.

## See Also


#### Reference
<a href="T_GSF_COMTRADE_Writer">Writer Class</a><br /><a href="N_GSF_COMTRADE">GSF.COMTRADE Namespace</a><br />