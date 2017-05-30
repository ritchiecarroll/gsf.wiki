# Common.Mid(*T*) Method 
 

Returns the value that is neither the largest nor the smallest.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T Mid<T>(
	T value1,
	T value2,
	T value3
)
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><T>

```

**VB**<br />
``` VB
Public Shared Function Mid(Of T As {<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of T)}) ( 
	value1 As T,
	value2 As T,
	value3 As T
) As T
```

**C++**<br />
``` C++
public:
generic<typename T>
where T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><T>
static T Mid(
	T value1, 
	T value2, 
	T value3
)
```

**F#**<br />
``` F#
static member Mid : 
        value1 : 'T * 
        value2 : 'T * 
        value3 : 'T -> 'T  when 'T : <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a> and <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><'T>

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value1</dt><dd>Type: *T*<br />Value 1.</dd><dt>value2</dt><dd>Type: *T*<br />Value 2.</dd><dt>value3</dt><dd>Type: *T*<br />Value 3.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd><a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the objects passed to and returned from this method.</dd></dl>

#### Return Value
Type: *T*<br />Result is the value that is neither the largest nor the smallest.

## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="N_GSF">GSF Namespace</a><br />