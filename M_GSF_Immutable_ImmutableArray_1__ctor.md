# ImmutableArray(*T*) Constructor (IEnumerable(*T*), Func(*T*, *T*))
 

Creates a new <a href="T_GSF_Immutable_ImmutableList_1">ImmutableList(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ImmutableArray(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T> items,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, T> formatter = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	items As <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a>(Of T),
	Optional formatter As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of T, T) = Nothing
)
```

**C++**<br />
``` C++
public:
ImmutableArray(
	<a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><T>^ items, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, T>^ formatter = nullptr
)
```

**F#**<br />
``` F#
new : 
        items : <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">IEnumerable</a><'T> * 
        ?formatter : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'T, 'T> 
(* Defaults:
        let _formatter = defaultArg formatter null
*)
-> ImmutableArray
```

**JavaScript**<br />
``` JavaScript
GSF.Immutable.ImmutableArray = function(items, formatter);
```


#### Parameters
&nbsp;<dl><dt>items</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/9eekhta0" target="_blank">System.Collections.Generic.IEnumerable</a>(<a href="T_GSF_Immutable_ImmutableArray_1">*T*</a>)<br />\[Missing <param name="items"/> documentation for "M:GSF.Immutable.ImmutableArray`1.#ctor(System.Collections.Generic.IEnumerable{`0},System.Func{`0,`0})"\]</dd><dt>formatter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_Immutable_ImmutableArray_1">*T*</a>, <a href="T_GSF_Immutable_ImmutableArray_1">*T*</a>)<br />\[Missing <param name="formatter"/> documentation for "M:GSF.Immutable.ImmutableArray`1.#ctor(System.Collections.Generic.IEnumerable{`0},System.Func{`0,`0})"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableArray_1">ImmutableArray(T) Class</a><br /><a href="Overload_GSF_Immutable_ImmutableArray_1__ctor">ImmutableArray(T) Overload</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />