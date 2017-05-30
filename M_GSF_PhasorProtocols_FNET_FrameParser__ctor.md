# FrameParser Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_FNET_FrameParser">FrameParser</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true,
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">ushort</a> frameRate = 10,
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency = <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>.Hz60,
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long</a> timeOffset = 110000000,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> stationName = "F-NET Unit"
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional checkSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	Optional trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional frameRate As <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">UShort</a> = 10,
	Optional nominalFrequency As <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> = <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>.Hz60,
	Optional timeOffset As <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">Long</a> = 110000000,
	Optional stationName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "F-NET Unit"
)
```

**C++**<br />
``` C++
public:
FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>::AllFrames, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">unsigned short</a> frameRate = 10, 
	<a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> nominalFrequency = <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>::Hz60, 
	<a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">long long</a> timeOffset = 110000000, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ stationName = L"F-NET Unit"
)
```

**F#**<br />
``` F#
new : 
        ?checkSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> * 
        ?trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?frameRate : <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">uint16</a> * 
        ?nominalFrequency : <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> * 
        ?timeOffset : <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">int64</a> * 
        ?stationName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _checkSumValidationFrameTypes = defaultArg checkSumValidationFrameTypes <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames
        let _trustHeaderLength = defaultArg trustHeaderLength true
        let _frameRate = defaultArg frameRate 10
        let _nominalFrequency = defaultArg nominalFrequency <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a>.Hz60
        let _timeOffset = defaultArg timeOffset 110000000
        let _stationName = defaultArg stationName "F-NET Unit"
*)
-> FrameParser
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FNET.FrameParser = function(checkSumValidationFrameTypes, trustHeaderLength, frameRate, nominalFrequency, timeOffset, stationName);
```


#### Parameters
&nbsp;<dl><dt>checkSumValidationFrameTypes (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">GSF.PhasorProtocols.CheckSumValidationFrameTypes</a><br />Frame types that should perform check-sum validation; default to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a></dd><dt>trustHeaderLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>frameRate (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s6eyk10z" target="_blank">System.UInt16</a><br />The defined frame rate of this <a href="P_GSF_PhasorProtocols_FNET_FrameParser_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>nominalFrequency (Optional)</dt><dd>Type: <a href="T_GSF_Units_EE_LineFrequency">GSF.Units.EE.LineFrequency</a><br />The nominal <a href="T_GSF_Units_EE_LineFrequency">LineFrequency</a> of this <a href="P_GSF_PhasorProtocols_FNET_FrameParser_ConfigurationFrame">ConfigurationFrame</a>.</dd><dt>timeOffset (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6yy583ek" target="_blank">System.Int64</a><br />The time offset of F-NET device in <a href="T_GSF_Ticks">Ticks</a>.</dd><dt>stationName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The station name of the F-NET device.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FNET_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_FNET">GSF.PhasorProtocols.FNET Namespace</a><br />