# TsscDecoder.Reset Method 
 

Resets the TSSC Decoder to the initial state.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Reset()
```

**VB**<br />
``` VB
Public Sub Reset
```

**C++**<br />
``` C++
public:
void Reset()
```

**F#**<br />
``` F#
member Reset : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function Reset();
```


## Remarks
TSSC is a stateful encoder that requires a state of the previous data to be maintained. Therefore, if the state ever becomes corrupt (out of order, dropped, corrupted, or duplicated) the state must be reset on both ends.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_TSSC_TsscDecoder">TsscDecoder Class</a><br /><a href="N_GSF_TimeSeries_Transport_TSSC">GSF.TimeSeries.Transport.TSSC Namespace</a><br />