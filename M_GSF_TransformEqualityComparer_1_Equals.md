# TransformEqualityComparer(*T*).Equals Method (*T*, *T*)
 

Determines whether the specified objects are equal.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Equals(
	T x,
	T y
)
```

**VB**<br />
``` VB
Public Function Equals ( 
	x As T,
	y As T
) As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> Equals(
	T x, 
	T y
) sealed
```

**F#**<br />
``` F#
abstract Equals : 
        x : 'T * 
        y : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
override Equals : 
        x : 'T * 
        y : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
```

**JavaScript**<br />
``` JavaScript
function Equals(x, y);
```


#### Parameters
&nbsp;<dl><dt>x</dt><dd>Type: <a href="T_GSF_TransformEqualityComparer_1">*T*</a><br />The first object of type *T* to compare.</dd><dt>y</dt><dd>Type: <a href="T_GSF_TransformEqualityComparer_1">*T*</a><br />The second object of type *T* to compare.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if the specified objects are equal; otherwise, false.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms132154" target="_blank">IEqualityComparer(T).Equals(T, T)</a><br />

## See Also


#### Reference
<a href="T_GSF_TransformEqualityComparer_1">TransformEqualityComparer(T) Class</a><br /><a href="Overload_GSF_TransformEqualityComparer_1_Equals">Equals Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />