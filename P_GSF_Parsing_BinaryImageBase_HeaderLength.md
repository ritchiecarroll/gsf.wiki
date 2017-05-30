# BinaryImageBase.HeaderLength Property 
 

Gets the length of the header portion of the <a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase</a> object.

**Namespace:**&nbsp;<a href="N_GSF_Parsing">GSF.Parsing</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected virtual <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> HeaderLength { get; }
```

**VB**<br />
``` VB
Protected Overridable ReadOnly Property HeaderLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
	Get
```

**C++**<br />
``` C++
protected:
virtual property <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> HeaderLength {
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> get ();
}
```

**F#**<br />
``` F#
abstract HeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
override HeaderLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> with get
```

**JavaScript**<br />
``` JavaScript
function get_HeaderLength();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>

## Remarks
This property is typically overridden by a specific protocol implementation.

## See Also


#### Reference
<a href="T_GSF_Parsing_BinaryImageBase">BinaryImageBase Class</a><br /><a href="N_GSF_Parsing">GSF.Parsing Namespace</a><br />