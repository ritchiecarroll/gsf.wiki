# LogStackTrace Constructor (Boolean, Int32, Int32)
 

Creates a stack trace object

**Namespace:**&nbsp;<a href="N_GSF_Diagnostics">GSF.Diagnostics</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public LogStackTrace(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> lookupFileInfo = true,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> skipCount = 0,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxStackFrames = 2147483647
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional lookupFileInfo As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true,
	Optional skipCount As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0,
	Optional maxStackFrames As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 2147483647
)
```

**C++**<br />
``` C++
public:
LogStackTrace(
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> lookupFileInfo = true, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> skipCount = 0, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxStackFrames = 2147483647
)
```

**F#**<br />
``` F#
new : 
        ?lookupFileInfo : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?skipCount : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?maxStackFrames : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _lookupFileInfo = defaultArg lookupFileInfo true
        let _skipCount = defaultArg skipCount 0
        let _maxStackFrames = defaultArg maxStackFrames 2147483647
*)
-> LogStackTrace
```

**JavaScript**<br />
``` JavaScript
GSF.Diagnostics.LogStackTrace = function(lookupFileInfo, skipCount, maxStackFrames);
```


#### Parameters
&nbsp;<dl><dt>lookupFileInfo (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />gets if the file paths need to be looked up.</dd><dt>skipCount (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the number of frames to skip.</dd><dt>maxStackFrames (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />the maximum number of frames in the stack trace.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Diagnostics_LogStackTrace">LogStackTrace Class</a><br /><a href="Overload_GSF_Diagnostics_LogStackTrace__ctor">LogStackTrace Overload</a><br /><a href="N_GSF_Diagnostics">GSF.Diagnostics Namespace</a><br />