# FrameParser Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameParser">FrameParser</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationFileName = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional checkSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	Optional trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional configurationFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>::AllFrames, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationFileName = nullptr
)
```

**F#**<br />
``` F#
new : 
        ?checkSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> * 
        ?trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?configurationFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _checkSumValidationFrameTypes = defaultArg checkSumValidationFrameTypes <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames
        let _trustHeaderLength = defaultArg trustHeaderLength true
        let _configurationFileName = defaultArg configurationFileName null
*)
-> FrameParser
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.FrameParser = function(checkSumValidationFrameTypes, trustHeaderLength, configurationFileName);
```


#### Parameters
&nbsp;<dl><dt>checkSumValidationFrameTypes (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">GSF.PhasorProtocols.CheckSumValidationFrameTypes</a><br />Frame types that should perform check-sum validation; default to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a></dd><dt>trustHeaderLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>configurationFileName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The required external BPA PDCstream INI based configuration file.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_BPAPDCstream_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />