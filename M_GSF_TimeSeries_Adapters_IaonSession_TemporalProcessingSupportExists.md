# IaonSession.TemporalProcessingSupportExists Method 
 

Gets flag that determines if temporal processing is supported in this <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TemporalProcessingSupportExists(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> collection = null
)
```

**VB**<br />
``` VB
Public Overridable Function TemporalProcessingSupportExists ( 
	Optional collection As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TemporalProcessingSupportExists(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ collection = nullptr
)
```

**F#**<br />
``` F#
abstract TemporalProcessingSupportExists : 
        ?collection : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _collection = defaultArg collection null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override TemporalProcessingSupportExists : 
        ?collection : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _collection = defaultArg collection null
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function TemporalProcessingSupportExists(collection);
```


#### Parameters
&nbsp;<dl><dt>collection (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Name of collection over which to check support (e.g., "InputAdapters"); or `null` for all collections.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />Flag that determines if temporal processing is supported in this <a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession</a>.

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Adapters_IaonSession">IaonSession Class</a><br /><a href="N_GSF_TimeSeries_Adapters">GSF.TimeSeries.Adapters Namespace</a><br />