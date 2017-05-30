# ProcessDictionary(*TKey*, *TValue*).ProcessItemFunction Property 
 

Gets or sets the user function used to process items in the list one at a time.

**Namespace:**&nbsp;<a href="N_GSF_Collections">GSF.Collections</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a> ProcessItemFunction { get; set; }
```

**VB**<br />
``` VB
Public Overridable Property ProcessItemFunction As <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>^ ProcessItemFunction {
	<a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>^ get ();
	void set (<a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>^ value);
}
```

**F#**<br />
``` F#
abstract ProcessItemFunction : <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a> with get, set
override ProcessItemFunction : <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ProcessItemFunction();
function set_ProcessItemFunction(value);
```


#### Property Value
Type: <a href="T_GSF_Collections_ProcessDictionary_2_ProcessItemFunctionSignature">ProcessDictionary(TKey, TValue).ProcessItemFunctionSignature</a>

## Remarks

This function and ProcessItemFunction cannot be defined at the same time.

A <a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue)</a> must be defined to process either a single item at a time or many items at once.

Implementation of this function makes <a href="T_GSF_Collections_QueueProcessingStyle">QueueProcessingStyle</a> = OneAtATime.


## See Also


#### Reference
<a href="T_GSF_Collections_ProcessDictionary_2">ProcessDictionary(TKey, TValue) Class</a><br /><a href="N_GSF_Collections">GSF.Collections Namespace</a><br />