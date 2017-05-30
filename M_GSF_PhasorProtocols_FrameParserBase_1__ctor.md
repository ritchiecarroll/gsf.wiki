# FrameParserBase(*TFrameIdentifier*) Constructor 
 

Creates a new <a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected FrameParserBase(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength
)
```

**VB**<br />
``` VB
Protected Sub New ( 
	checkSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>,
	trustHeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
)
```

**C++**<br />
``` C++
protected:
FrameParserBase(
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> checkSumValidationFrameTypes, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> trustHeaderLength
)
```

**F#**<br />
``` F#
new : 
        checkSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> * 
        trustHeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> -> FrameParserBase
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.FrameParserBase = function(checkSumValidationFrameTypes, trustHeaderLength);
```


#### Parameters
&nbsp;<dl><dt>checkSumValidationFrameTypes</dt><dd>Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">GSF.PhasorProtocols.CheckSumValidationFrameTypes</a><br />Frame types that should perform check-sum validation; default to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a></dd><dt>trustHeaderLength</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if header lengths should be trusted over parsed byte count.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />