# UInt24.RightShift Operator 
 

Returns value after right shifts of first value by the number of bits specified by second value.

**Namespace:**&nbsp;<a href="N_GSF">GSF</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_UInt24">UInt24</a> operator >>(
	<a href="T_GSF_UInt24">UInt24</a> value,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> shifts
)
```

**VB**<br />
``` VB
Public Shared Operator >> ( 
	value As <a href="T_GSF_UInt24">UInt24</a>,
	shifts As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
) As <a href="T_GSF_UInt24">UInt24</a>
```

**C++**<br />
``` C++
public:
static <a href="T_GSF_UInt24">UInt24</a> operator >>(
	<a href="T_GSF_UInt24">UInt24</a> value, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> shifts
)
```

**F#**<br />
``` F#
static let inline (>>>)
        value : <a href="T_GSF_UInt24">UInt24</a> * 
        shifts : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>  : <a href="T_GSF_UInt24">UInt24</a>
```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>value</dt><dd>Type: <a href="T_GSF_UInt24">GSF.UInt24</a><br /><a href="T_GSF_UInt24">UInt24</a> value to right shift.</dd><dt>shifts</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br /><a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a> value indicating the number of bits to right shift by.</dd></dl>

#### Return Value
Type: <a href="T_GSF_UInt24">UInt24</a><br /><a href="T_GSF_UInt24">UInt24</a> value as result of right shift operation.

## See Also


#### Reference
<a href="T_GSF_UInt24">UInt24 Structure</a><br /><a href="N_GSF">GSF Namespace</a><br />