# ImmutableList(*T*) Constructor (Int32, Func(*T*, *T*))
 

Creates a new <a href="T_GSF_Immutable_ImmutableList_1">ImmutableList(T)</a>.

**Namespace:**&nbsp;<a href="N_GSF_Immutable">GSF.Immutable</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ImmutableList(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> capacity,
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, T> formatter = null
)
```

**VB**<br />
``` VB
Public Sub New ( 
	capacity As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	Optional formatter As <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a>(Of T, T) = Nothing
)
```

**C++**<br />
``` C++
public:
ImmutableList(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> capacity, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><T, T>^ formatter = nullptr
)
```

**F#**<br />
``` F#
new : 
        capacity : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?formatter : <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">Func</a><'T, 'T> 
(* Defaults:
        let _formatter = defaultArg formatter null
*)
-> ImmutableList
```

**JavaScript**<br />
``` JavaScript
GSF.Immutable.ImmutableList = function(capacity, formatter);
```


#### Parameters
&nbsp;<dl><dt>capacity</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />\[Missing <param name="capacity"/> documentation for "M:GSF.Immutable.ImmutableList`1.#ctor(System.Int32,System.Func{`0,`0})"\]</dd><dt>formatter (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb549151" target="_blank">System.Func</a>(<a href="T_GSF_Immutable_ImmutableList_1">*T*</a>, <a href="T_GSF_Immutable_ImmutableList_1">*T*</a>)<br />\[Missing <param name="formatter"/> documentation for "M:GSF.Immutable.ImmutableList`1.#ctor(System.Int32,System.Func{`0,`0})"\]</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Immutable_ImmutableList_1">ImmutableList(T) Class</a><br /><a href="Overload_GSF_Immutable_ImmutableList_1__ctor">ImmutableList(T) Overload</a><br /><a href="N_GSF_Immutable">GSF.Immutable Namespace</a><br />