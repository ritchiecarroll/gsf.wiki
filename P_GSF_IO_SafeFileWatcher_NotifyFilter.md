# SafeFileWatcher.NotifyFilter Property 
 

Gets or sets the type of changes to watch for.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> NotifyFilter { get; set; }
```

**VB**<br />
``` VB
Public Property NotifyFilter As <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
property <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> NotifyFilter {
	<a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> get ();
	void set (<a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> value);
}
```

**F#**<br />
``` F#
member NotifyFilter : <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> with get, set

```

**JavaScript**<br />
``` JavaScript
function get_NotifyFilter();
function set_NotifyFilter(value);
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a><br />One of the <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> values. The default is the bitwise OR combination of LastWrite, FileName, and DirectoryName.

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The value is not a valid bitwise OR combination of the <a href="http://msdn2.microsoft.com/en-us/library/e0bz1b32" target="_blank">NotifyFilters</a> values.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/eeh58hzz" target="_blank">InvalidEnumArgumentException</a></td><td>The value that is being set is not valid.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />