# CommonFrameHeader.PhasorAngleFormat Property 
 

Gets or sets the <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> for the <a href="T_GSF_PhasorProtocols_IPhasorDefinition">IPhasorDefinition</a> objects.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> PhasorAngleFormat { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property PhasorAngleFormat As <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> PhasorAngleFormat {
	<a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> get ();
	void set (<a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> value);
}
```

**F#**<br />
``` F#
abstract PhasorAngleFormat : <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> with get, set
override PhasorAngleFormat : <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_PhasorAngleFormat();
function set_PhasorAngleFormat(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_AngleFormat">AngleFormat</a>

## Remarks
Base class defines default angle format since this is rarely not radians.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_CommonFrameHeader">CommonFrameHeader Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />