# FrameParser Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true,
	<a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> messagePeriod = <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a>.DefaultRate
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional checkSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames,
	Optional trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional messagePeriod As <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> = <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a>.DefaultRate
)
```

**C++**<br />
``` C++
public:
FrameParser(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes = <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>::AllFrames, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength = true, 
	<a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> messagePeriod = <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a>::DefaultRate
)
```

**F#**<br />
``` F#
new : 
        ?checkSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> * 
        ?trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?messagePeriod : <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> 
(* Defaults:
        let _checkSumValidationFrameTypes = defaultArg checkSumValidationFrameTypes <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>.AllFrames
        let _trustHeaderLength = defaultArg trustHeaderLength true
        let _messagePeriod = defaultArg messagePeriod <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a>.DefaultRate
*)
-> FrameParser
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.FrameParser = function(checkSumValidationFrameTypes, trustHeaderLength, messagePeriod);
```


#### Parameters
&nbsp;<dl><dt>checkSumValidationFrameTypes (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">GSF.PhasorProtocols.CheckSumValidationFrameTypes</a><br />Frame types that should perform check-sum validation; default to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a></dd><dt>trustHeaderLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd><dt>messagePeriod (Optional)</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">GSF.PhasorProtocols.SelFastMessage.MessagePeriod</a><br />The desired <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> for SEL device connection.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_FrameParser">FrameParser Class</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />