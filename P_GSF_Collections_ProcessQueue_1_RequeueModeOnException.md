# ProcessQueue(*T*).RequeueModeOnException Property 
 

Gets or sets the mode of insertion used (prefix or suffix) when at item is placed back into the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> after an exception occurs while processing.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> RequeueModeOnException { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property RequeueModeOnException As <a href="T_GSF_Collections_RequeueMode">RequeueMode</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> RequeueModeOnException {
	<a href="T_GSF_Collections_RequeueMode">RequeueMode</a> get ();
	void set (<a href="T_GSF_Collections_RequeueMode">RequeueMode</a> value);
}
```

**F#**<br />
``` F#
abstract RequeueModeOnException : <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> with get, set
override RequeueModeOnException : <a href="T_GSF_Collections_RequeueMode">RequeueMode</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_RequeueModeOnException();
function set_RequeueModeOnException(value);
```


#### Property Value
Type: <a href="T_GSF_Collections_RequeueMode">RequeueMode</a>

## Remarks
Only relevant when RequeueOnException = True.

## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />