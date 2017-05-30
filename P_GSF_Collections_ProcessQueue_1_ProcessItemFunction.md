# ProcessQueue(*T*).ProcessItemFunction Property 
 

Gets or sets the user function for processing individual items in the <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> one at a time.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> ProcessItemFunction { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ProcessItemFunction As <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>^ ProcessItemFunction {
	<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>^ get ();
	void set (<a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>^ value);
}
```

**F#**<br />
``` F#
abstract ProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> with get, set
override ProcessItemFunction : <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ProcessItemFunction();
function set_ProcessItemFunction(value);
```


#### Property Value
Type: <a href="T_GSF_Collections_ProcessQueue_1_ProcessItemFunctionSignature">ProcessQueue(T).ProcessItemFunctionSignature</a>

## Remarks

Cannot be defined simultaneously with <a href="P_GSF_Collections_ProcessQueue_1_ProcessItemsFunction">ProcessItemsFunction</a>.

A <a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T)</a> must be defined to process a single item at a time or many items at once.

Implementation makes ProcessingStyle = OneAtATime.


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessQueue_1">ProcessQueue(T) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />