# ChannelFrameParsingStateBase(*T*).CreateNewCell Property 
 

Gets reference to delegate used to create a new <a href="T_GSF_PhasorProtocols_IChannelCell">IChannelCell</a> object.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><T> CreateNewCell { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property CreateNewCell As <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a>(Of T)
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><T>^ CreateNewCell {
	<a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><T>^ get ();
}
```

**F#**<br />
``` F#
abstract CreateNewCell : <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><'T> with get
override CreateNewCell : <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a><'T> with get
```

**JavaScript**<br />
``` JavaScript
function get_CreateNewCell();

```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_CreateNewCellFunction_1">CreateNewCellFunction</a>(<a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">*T*</a>)

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelFrameParsingState_1_CreateNewCell">IChannelFrameParsingState(T).CreateNewCell</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelFrameParsingStateBase_1">ChannelFrameParsingStateBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />