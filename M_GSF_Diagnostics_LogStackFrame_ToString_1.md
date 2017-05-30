# LogStackFrame.ToString Method (StringBuilder)
 

Appends the details of this stack frame to the provided .

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a> stringBuilder
)
```

**VB**<br />
``` VB
Public Sub ToString ( 
	stringBuilder As <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a>
)
```

**C++**<br />
``` C++
public:
void ToString(
	<a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a>^ stringBuilder
)
```

**F#**<br />
``` F#
member ToString : 
        stringBuilder : <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">StringBuilder</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function ToString(stringBuilder);
```


#### Parameters
&nbsp;<dl><dt>stringBuilder</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/y9sxk6fy" target="_blank">System.Text.StringBuilder</a><br />where to append this class information</dd></dl>

## Remarks
Does not append a <a href="http://msdn2.microsoft.com/en-us/library/68ah771x" target="_blank">NewLine</a> to the end of the line.

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogStackFrame">LogStackFrame Class</a><br /><a href="Overload_GSF_Diagnostics_LogStackFrame_ToString">ToString Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />