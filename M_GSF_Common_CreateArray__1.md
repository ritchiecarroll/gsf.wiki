# Common.CreateArray(*T*) Method (Int32)
 

Creates a strongly-typed Array.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static T[] CreateArray<T>(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)

```

**VB**<br />
``` VB
Public Shared Function CreateArray(Of T) ( 
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As T()
```

**C++**<br />
``` C++
public:
generic<typename T>
static array<T>^ CreateArray(
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
static member CreateArray : 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> 'T[] 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Desired length of new array.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T</dt><dd>Return type for new array.</dd></dl>

#### Return Value
Type: *T*[]<br />New array of specified type.

## Remarks

It is expected that this function will only be used in Visual Basic.NET.

The Array.CreateInstance provides better performance and more direct CLR access for array creation (not to mention less confusion on the matter of array lengths) in VB.NET, however the returned System.Array is not typed properly. This function properly casts the return array based on the type specification helping when Option Strict is enabled.


## Examples

**VB**<br />
``` VB
Dim buffer As Byte() = CreateArray(Of Byte)(12)
Dim matrix As Integer()() = CreateArray(Of Integer())(10)
```


## See Also


#### Reference
<a href="T_GSF_Common">Common Class</a><br /><a href="Overload_GSF_Common_CreateArray">CreateArray Overload</a><br /><a href="N_GSF">GSF Namespace</a><br />