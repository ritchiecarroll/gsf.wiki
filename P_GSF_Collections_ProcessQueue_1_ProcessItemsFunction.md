# ProcessQueue(*T*).ProcessItemsFunction Property 
 

Gets or sets the user function for processing multiple items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> at once.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> ProcessItemsFunction { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ProcessItemsFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ ProcessItemsFunction {
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ get ();
	void set (<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>^ value);
}
```

**F#**<br />
``` F#
abstract ProcessItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> with get, set
override ProcessItemsFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ProcessItemsFunction();
function set_ProcessItemsFunction(value);
```


#### Property Value
Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemsFunctionSignature">ProcessQueue(T).ProcessItemsFunctionSignature</a>

## Remarks

This function and <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemFunction">ProcessItemFunction</a> cannot be defined at the same time

A <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> must be defined to process a single item at a time or many items at once

Implementation of this function makes ProcessingStyle = ManyAtOnce


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />