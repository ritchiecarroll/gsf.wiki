# FrameParser Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_Macrodyne_FrameParser">FrameParser</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true,
	<a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> protocolVersion = <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a>.M,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> configurationFileName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> deviceLabel = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional checkSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	Optional trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional protocolVersion As <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> = <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a>.M,
	Optional configurationFileName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional deviceLabel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
)
```

**C++**<br />
``` C++
public:
FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>::AllFrames, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true, 
	<a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> protocolVersion = <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a>::M, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ configurationFileName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ deviceLabel = nullptr
)
```

**F#**<br />
``` F#
new : 
        ?checkSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> * 
        ?trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?protocolVersion : <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a> * 
        ?configurationFileName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?deviceLabel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _checkSumValidationFrameTypes = defaultArg checkSumValidationFrameTypes <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames
        let _trustHeaderLength = defaultArg trustHeaderLength true
        let _protocolVersion = defaultArg protocolVersion <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">ProtocolVersion</a>.M
        let _configurationFileName = defaultArg configurationFileName null
        let _deviceLabel = defaultArg deviceLabel null
*)
-> FrameParser
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.Macrodyne.FrameParser = function(checkSumValidationFrameTypes, trustHeaderLength, protocolVersion, configurationFileName, deviceLabel);
```


#### Parameters
&nbsp;<dl><dt>checkSumValidationFrameTypes (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">GSF.PhasorProtocols.CheckSumValidationFrameTypes</a><br />Frame types that should perform check-sum validation; default to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a></dd><dt>trustHeaderLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>protocolVersion (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_Macrodyne_ProtocolVersion">GSF.PhasorProtocols.Macrodyne.ProtocolVersion</a><br />The protocol version that the parser should use.</dd><dt>configurationFileName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The optional external Macrodyne configuration in BPA PDCstream INI file based format.</dd><dt>deviceLabel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The INI section device label to use.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_Macrodyne_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_Macrodyne">GSF.PhasorProtocols.Macrodyne Namespace</a><br />