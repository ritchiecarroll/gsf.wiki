# ImmutableArray(*T*) Constructor (Int32, Func(*T*, *T*))
 

Creates a new <a href="T_GSF_Immutable_ImmutableList_1">ImmutableList(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ImmutableArray(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, T> formatter = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	size As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional formatter As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of T, T) = Nothing
)
```

**C++**<br />
``` C++
public:
ImmutableArray(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> size, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, T>^ formatter = nullptr
)
```

**F#**<br />
``` F#
new : 
        size : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?formatter : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'T, 'T> 
(* Defaults:
        let _formatter = defaultArg formatter null
*)
-> ImmutableArray
```

**JavaScript**<br />
``` JavaScript
GSF.Immutable.ImmutableArray = function(size, formatter);
```


#### Parameters
&nbsp;<dl><dt>size</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="size"/> documentation for "M:GSF.Immutable.ImmutableArray`1.#ctor(System.Int32,System.Func{`0,`0})"\]</dd><dt>formatter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_Immutable_ImmutableArray_1">*T*</a>, <a href="T_GSF_Immutable_ImmutableArray_1">*T*</a>)<br />\[Missing <param name="formatter"/> documentation for "M:GSF.Immutable.ImmutableArray`1.#ctor(System.Int32,System.Func{`0,`0})"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableArray_1">ImmutableArray(T) Class</a><br /><a href="Overload_GSF_Immutable_ImmutableArray_1__ctor">ImmutableArray(T) Overload</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />