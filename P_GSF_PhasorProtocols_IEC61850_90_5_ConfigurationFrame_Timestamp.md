# ConfigurationFrame.Timestamp Property 
 

Gets or sets exact timestamp, in ticks, of the data represented by this <a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_Ticks">Ticks</a> Timestamp { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property Timestamp As <a href="T_GSF_Ticks">Ticks</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Ticks">Ticks</a> Timestamp {
	<a href="T_GSF_Ticks">Ticks</a> get () override;
	void set (<a href="T_GSF_Ticks">Ticks</a> value) override;
}
```

**F#**<br />
``` F#
abstract Timestamp : <a href="T_GSF_Ticks">Ticks</a> with get, set
override Timestamp : <a href="T_GSF_Ticks">Ticks</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Timestamp();
function set_Timestamp(value);
```


#### Property Value
Type: <a href="T_GSF_Ticks">Ticks</a>

#### Implements
<a href="P_GSF_TimeSeries_IFrame_Timestamp">IFrame.Timestamp</a><br />

## Remarks
The value of this property represents the number of 100-nanosecond intervals that have elapsed since 12:00:00 midnight, January 1, 0001.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_IEC61850_90_5_ConfigurationFrame">ConfigurationFrame Class</a><br /><a href="N_GSF_PhasorProtocols_IEC61850_90_5">GSF.PhasorProtocols.IEC61850_90_5 Namespace</a><br />