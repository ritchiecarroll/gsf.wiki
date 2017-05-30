# SafeFileWatcher Constructor (String, String)
 

Initializes a new instance of the <a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher</a> class, given the specified directory and type of files to monitor.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public SafeFileWatcher(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> path,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> filter
)
```

**VB**<br />
``` VB
Public Sub New ( 
	path As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	filter As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
SafeFileWatcher(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ path, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ filter
)
```

**F#**<br />
``` F#
new : 
        path : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        filter : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> SafeFileWatcher
```

**JavaScript**<br />
``` JavaScript
GSF.IO.SafeFileWatcher = function(path, filter);
```


#### Parameters
&nbsp;<dl><dt>path</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The directory to monitor, in standard or Universal Naming Convention (UNC) notation.</dd><dt>filter</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />The type of files to watch. For example, "*.txt" watches for changes to all text files.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/27426hcy" target="_blank">ArgumentNullException</a></td><td>The *path* parameter is null. -or- The *filter* parameter is null.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/3w1b3114" target="_blank">ArgumentException</a></td><td>The *path* parameter is an empty string (""). -or- The path specified through the *path* parameter does not exist.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_IO_SafeFileWatcher">SafeFileWatcher Class</a><br /><a href="Overload_GSF_IO_SafeFileWatcher__ctor">SafeFileWatcher Overload</a><br /><a href="N_GSF_IO">GSF.IO Namespace</a><br />