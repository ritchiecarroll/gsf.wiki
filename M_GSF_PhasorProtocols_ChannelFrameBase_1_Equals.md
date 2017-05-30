# ChannelFrameBase(*T*).Equals Method (IFrame)
 

Determines whether the specified <a href="T_GSF_TimeSeries_IFrame">IFrame</a> is equal to the current <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Equals(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a> other
)
```

**VB**<br />
``` VB
Public Overridable Function Equals ( 
	other As <a href="T_GSF_TimeSeries_IFrame">IFrame</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Equals(
	<a href="T_GSF_TimeSeries_IFrame">IFrame</a>^ other
)
```

**F#**<br />
``` F#
abstract Equals : 
        other : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Equals : 
        other : <a href="T_GSF_TimeSeries_IFrame">IFrame</a> -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Equals(other);
```


#### Parameters
&nbsp;<dl><dt>other</dt><dd>Type: <a href="T_GSF_TimeSeries_IFrame">GSF.TimeSeries.IFrame</a><br />The <a href="T_GSF_TimeSeries_IFrame">IFrame</a> to compare with the current <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified <a href="T_GSF_TimeSeries_IFrame">IFrame</a> is equal to the current <a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T)</a>; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms131190" target="_blank">IEquatable(T).Equals(T)</a><br />

## Remarks
This frame implementation compares itself by timestamp.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelFrameBase_1">ChannelFrameBase(T) Class</a><br /><a href="Overload_GSF_PhasorProtocols_ChannelFrameBase_1_Equals">Equals Overload</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />