# ProcessQueue(*T*).RequeueModeOnTimeout Property 
 

Gets or sets the mode of insertion used (prefix or suffix) when at item is placed back into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> after processing times out.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> RequeueModeOnTimeout { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property RequeueModeOnTimeout As <a href="T_GSF_Collections_RequeueMode">RequeueMode</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> RequeueModeOnTimeout {
	<a href="T_GSF_Collections_RequeueMode">RequeueMode</a> get ();
	void set (<a href="T_GSF_Collections_RequeueMode">RequeueMode</a> value);
}
```

**F#**<br />
``` F#
abstract RequeueModeOnTimeout : <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> with get, set
override RequeueModeOnTimeout : <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RequeueModeOnTimeout();
function set_RequeueModeOnTimeout(value);
```


#### Property Value
Type: <a href="T_GSF_Collections_RequeueMode">RequeueMode</a>

## Remarks
Only relevant when RequeueOnTimeout = True.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />