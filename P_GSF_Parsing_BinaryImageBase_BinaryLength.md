# BinaryImageBase.BinaryLength Property 
 

Gets the length of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinaryLength { get; }
```

**VB**<br />
``` VB
Public Overridable ReadOnly Property BinaryLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
public:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> BinaryLength {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
}
```

**F#**<br />
``` F#
abstract BinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override BinaryLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_BinaryLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

#### Implements
<a href="P_GSF_Parsing_ISupportBinaryImage_BinaryLength">ISupportBinaryImage.BinaryLength</a><br />

## Remarks
This property is not typically overridden since it is the sum of the header, body and footer lengths.

## See Also


#### Reference
<a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />