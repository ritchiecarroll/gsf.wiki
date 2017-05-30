# IsamDataFileBase(*T*).FileData Property 
 

Gets the underlying <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> of the file.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
protected <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> FileData { get; }
```

**VB**<br />
``` VB
Protected ReadOnly Property FileData As <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>
	Get
```

**C++**<br />
``` C++
protected:
property <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>^ FileData {
	<a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>^ get ();
}
```

**F#**<br />
``` F#
member FileData : <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a> with get

```

**JavaScript**<br />
``` JavaScript
function get_FileData();

```


#### Property Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>

## Remarks
Thread-safety Warning: A lock must be obtained on FileData before accessing it.

## See Also


#### Reference
<a href="T_GSF_IO_IsamDataFileBase_1">IsamDataFileBase(T) Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />