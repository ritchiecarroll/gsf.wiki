# PacketBase.AllowQueuedPublication Property 
 

Gets flag that determines if frame image can queued for publication or should be processed immediately.

**Namespace:**&nbsp;<a href="N_GSF_Historian_Packets">GSF.Historian.Packets</a><br />**Assembly:**&nbsp;GSF.Historian (in GSF.Historian.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowQueuedPublication { get; }
```

**VB**<br />
``` VB
Public ReadOnly Property AllowQueuedPublication As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowQueuedPublication {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get () sealed;
}
```

**F#**<br />
``` F#
abstract AllowQueuedPublication : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
override AllowQueuedPublication : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_AllowQueuedPublication();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

#### Implements
<a href="P_GSF_Parsing_ISupportFrameImage_1_AllowQueuedPublication">ISupportFrameImage(TTypeIdentifier).AllowQueuedPublication</a><br />

## Remarks
Some frames, e.g., a configuration or key frame, may be critical to processing of other frames. In this case, these types of frames should be published immediately so that subsequent frame parsing can have access to needed critical information.

## See Also


#### Reference
<a href="T_GSF_Historian_Packets_PacketBase">PacketBase Class</a><br /><a href="N_GSF_Historian_Packets">GSF.Historian.Packets Namespace</a><br />