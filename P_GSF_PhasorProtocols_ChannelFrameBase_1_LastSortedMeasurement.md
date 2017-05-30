# ChannelFrameBase(*T*).LastSortedMeasurement Property 
 

Gets or sets reference to last <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> that was sorted into this <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> LastSortedMeasurement { get; set; }
```

**VB**<br />
``` VB
Public Property LastSortedMeasurement As <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ LastSortedMeasurement {
	<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ get () sealed;
	void set (<a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract LastSortedMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> with get, set
override LastSortedMeasurement : <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_LastSortedMeasurement();
function set_LastSortedMeasurement(value);
```


#### Property Value
Type: <a href="T_GSF_TimeSeries_IMeasurement">IMeasurement</a>

#### Implements
<a href="P_GSF_TimeSeries_IFrame_LastSortedMeasurement">IFrame.LastSortedMeasurement</a><br />

## Remarks
This value is used to help monitor slow moving measurements that are being sorted into the <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />