# TransformEqualityComparer(*T*).GetHashCode Method (*T*)
 

Returns a hash code for the specified object.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GetHashCode(
	T obj
)
```

**VB**<br />
``` VB
Public Function GetHashCode ( 
	obj As T
) As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> GetHashCode(
	T obj
) sealed
```

**F#**<br />
``` F#
abstract GetHashCode : 
        obj : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
override GetHashCode : 
        obj : 'T -> <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
```

**JavaScript**<br />
``` JavaScript
function GetHashCode(obj);
```


#### Parameters
&nbsp;<dl><dt>obj</dt><dd>Type: <a href="T_GSF_TransformEqualityComparer_1">*T*</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> for which a hash code is to be returned.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a><br />A hash code for the specified object.

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/ms132155" target="_blank">IEqualityComparer(T).GetHashCode(T)</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The type of *obj* is a reference type and *obj* is null.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_TransformEqualityComparer_1">TransformEqualityComparer(T) Class</a><br /><a href="Overload_GSF_TransformEqualityComparer_1_GetHashCode">GetHashCode Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />