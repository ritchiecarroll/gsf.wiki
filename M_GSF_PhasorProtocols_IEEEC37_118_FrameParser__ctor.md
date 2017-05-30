# FrameParser Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true,
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a> draftRevision = <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a>.Draft7
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional checkSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	Optional trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional draftRevision As <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a> = <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a>.Draft7
)
```

**C++**<br />
``` C++
public:
FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>::AllFrames, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true, 
	<a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a> draftRevision = <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a>::Draft7
)
```

**F#**<br />
``` F#
new : 
        ?checkSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> * 
        ?trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?draftRevision : <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a> 
(* Defaults:
        let _checkSumValidationFrameTypes = defaultArg checkSumValidationFrameTypes <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames
        let _trustHeaderLength = defaultArg trustHeaderLength true
        let _draftRevision = defaultArg draftRevision <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a>.Draft7
*)
-> FrameParser
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.IEEEC37_118.FrameParser = function(checkSumValidationFrameTypes, trustHeaderLength, draftRevision);
```


#### Parameters
&nbsp;<dl><dt>checkSumValidationFrameTypes (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">GSF.PhasorProtocols.CheckSumValidationFrameTypes</a><br />Frame types that should perform check-sum validation; default to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a></dd><dt>trustHeaderLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>draftRevision (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">GSF.PhasorProtocols.IEEEC37_118.DraftRevision</a><br />The <a href="T_GSF_PhasorProtocols_IEEEC37_118_DraftRevision">DraftRevision</a> of this <a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser</a>.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEEEC37_118_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_IEEEC37_118">GSF.PhasorProtocols.IEEEC37_118 Namespace</a><br />