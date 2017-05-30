# IValueExpressionScope(*T*).Instance Property 
 

Gets or sets the current *T* instance.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
T Instance { get; set; }
```

**VB**<br />
``` VB
Property Instance As T
	Get
	Set
```

**C++**<br />
``` C++
property T Instance {
	T get ();
	void set (T value);
}
```

**F#**<br />
``` F#
abstract Instance : 'T with get, set

```

**JavaScript**<br />
``` JavaScript
function get_Instance();
function set_Instance(value);
```


#### Property Value
Type: <a href="T_GSF_ComponentModel_IValueExpressionScope_1">*T*</a>

## Remarks
By using the <a href="M_GSF_ComponentModel_ValueExpressionParser_ReplaceThisKeywords">ReplaceThisKeywords(String, String)</a> function, expressions can reference the current *T* instance using the `this` keyword. See <a href="M_GSF_ComponentModel_ValueExpressionParser_1_CreateInstance__1">CreateInstance(TExpressionScope)(IEnumerable(PropertyInfo), TypeRegistry)</a>.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_IValueExpressionScope_1">IValueExpressionScope(T) Interface</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />