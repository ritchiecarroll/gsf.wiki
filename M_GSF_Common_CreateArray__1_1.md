# Common.CreateArray(*T*) Method (Int32, *T*)
 

Creates a strongly-typed Array with an initial value parameter.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T[] CreateArray<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length,
	T initialValue
)

```

**VB**<br />
``` VB
Public Shared Function CreateArray(Of T) ( 
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	initialValue As T
) As T()
```

**C++**<br />
``` C++
public:
generic<typename T>
static array<T>^ CreateArray(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length, 
	T initialValue
)
```

**F#**<br />
``` F#
static member CreateArray : 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        initialValue : 'T -> 'T[] 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired length of new array.</dd><dt>initialValue</dt><dd>Type: *T*<br />Value used to initialize all array elements.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Return type for new array.</dd></dl>

#### Return Value
Type: *T*[]<br />New array of specified type.

## Remarks
It is expected that this function will only be used in Visual Basic.NET.

## Examples

**VB**<br />
``` VB
Dim elements As Integer() = CreateArray(12, -1)
Dim names As String() = CreateArray(100, "undefined")
```


## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="Overload_GSF_Common_CreateArray">CreateArray Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />