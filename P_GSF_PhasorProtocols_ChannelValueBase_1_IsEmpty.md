# ChannelValueBase(*T*).IsEmpty Property 
 

Gets boolean value that determines if none of the composite values of <a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T)</a> have been assigned a value.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public abstract <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsEmpty { get; }
```

**VB**<br />
``` VB
Public MustOverride ReadOnly Property IsEmpty As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> IsEmpty {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () abstract;
}
```

**F#**<br />
``` F#
abstract IsEmpty : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_IsEmpty();

```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />`true`, if no composite values have been assigned a value; otherwise, `false`.

#### Implements
<a href="P_GSF_PhasorProtocols_IChannelValue_1_IsEmpty">IChannelValue(T).IsEmpty</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_ChannelValueBase_1">ChannelValueBase(T) Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />