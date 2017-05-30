# ValueExpressionScopeBase(*T*).Instance Property 
 

Gets or sets the current *T* instance.

**Namespace:**&nbsp;<a href="N_GSF_ComponentModel">GSF.ComponentModel</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public T Instance { get; set; }
```

**VB**<br />
``` VB
Public Property Instance As T
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property T Instance {
	T get () sealed;
	void set (T value) sealed;
}
```

**F#**<br />
``` F#
abstract Instance : 'T with get, set
override Instance : 'T with get, set
```

**JavaScript**<br />
``` JavaScript
function get_Instance();
function set_Instance(value);
```


#### Property Value
Type: <a href="T_GSF_ComponentModel_ValueExpressionScopeBase_1">*T*</a>

#### Implements
<a href="P_GSF_ComponentModel_IValueExpressionScope_1_Instance">IValueExpressionScope(T).Instance</a><br />

## Remarks
By using the <a href="M_GSF_ComponentModel_ValueExpressionParser_ReplaceThisKeywords">ReplaceThisKeywords(String, String)</a> function, expressions can reference the current *T* instance using the `this` keyword. See <a href="M_GSF_ComponentModel_ValueExpressionParser_1_CreateInstance__1">CreateInstance(TExpressionScope)(IEnumerable(PropertyInfo), TypeRegistry)</a>.

## See Also


#### Reference
<a href="T_GSF_ComponentModel_ValueExpressionScopeBase_1">ValueExpressionScopeBase(T) Class</a><br /><a href="N_GSF_ComponentModel">GSF.ComponentModel Namespace</a><br />