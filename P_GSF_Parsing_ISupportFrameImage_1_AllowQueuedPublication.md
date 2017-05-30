# ISupportFrameImage(*TTypeIdentifier*).AllowQueuedPublication Property 
 

Gets flag that determines if frame image can queued for publication or should be processed immediately.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowQueuedPublication { get; }
```

**VB**<br />
``` VB
ReadOnly Property AllowQueuedPublication As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
	Get
```

**C++**<br />
``` C++
property <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> AllowQueuedPublication {
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> get ();
}
```

**F#**<br />
``` F#
abstract AllowQueuedPublication : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_AllowQueuedPublication();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>

## Remarks
Some frames, e.g., a configuration or key frame, may be critical to processing of other frames. In this case, these types of frames should be published immediately so that subsequent frame parsing can have access to needed critical information.

## See Also


#### Reference
<a href="T_GSF_Parsing_ISupportFrameImage_1">ISupportFrameImage(TTypeIdentifier) Interface</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />