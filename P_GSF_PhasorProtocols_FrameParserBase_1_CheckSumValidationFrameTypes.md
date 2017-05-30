# FrameParserBase(*TFrameIdentifier*).CheckSumValidationFrameTypes Property 
 

Gets or sets flags that determine if check-sums for specified frames should be validated.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> CheckSumValidationFrameTypes { get; set; }
```

**VB**<br />
``` VB
Public Property CheckSumValidationFrameTypes As <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> CheckSumValidationFrameTypes {
	<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> get () sealed;
	void set (<a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> value) sealed;
}
```

**F#**<br />
``` F#
abstract CheckSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> with get, set
override CheckSumValidationFrameTypes : <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_CheckSumValidationFrameTypes();
function set_CheckSumValidationFrameTypes(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">CheckSumValidationFrameTypes</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IFrameParser_CheckSumValidationFrameTypes">IFrameParser.CheckSumValidationFrameTypes</a><br />

## Remarks
It is expected that this will normally be set to <a href="T_GSF_PhasorProtocols_CheckSumValidationFrameTypes">AllFrames</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_FrameParserBase_1">FrameParserBase(TFrameIdentifier) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />