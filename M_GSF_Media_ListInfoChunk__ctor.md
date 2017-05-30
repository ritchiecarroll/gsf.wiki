# ListInfoChunk Constructor 
 

Reads a new WAVE list info section from the specified stream.

**Namespace:**&nbsp;<a href="N_GSF_Media">GSF.Media</a><br />**Assembly:**&nbsp;GSF.Media (in GSF.Media.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public ListInfoChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a> preRead,
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> source
)
```

**VB**<br />
``` VB
Public Sub New ( 
	preRead As <a href="T_GSF_Media_RiffChunk">RiffChunk</a>,
	source As <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>
)
```

**C++**<br />
``` C++
public:
ListInfoChunk(
	<a href="T_GSF_Media_RiffChunk">RiffChunk</a>^ preRead, 
	<a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a>^ source
)
```

**F#**<br />
``` F#
new : 
        preRead : <a href="T_GSF_Media_RiffChunk">RiffChunk</a> * 
        source : <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">Stream</a> -> ListInfoChunk
```

**JavaScript**<br />
``` JavaScript
GSF.Media.ListInfoChunk = function(preRead, source);
```


#### Parameters
&nbsp;<dl><dt>preRead</dt><dd>Type: <a href="T_GSF_Media_RiffChunk">GSF.Media.RiffChunk</a><br />Pre-parsed <a href="T_GSF_Media_RiffChunk">RiffChunk</a> header.</dd><dt>source</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/8f86tw9e" target="_blank">System.IO.Stream</a><br />Source stream to read data from.</dd></dl>

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>WAVE list info section is too small, wave file corrupted.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Media_ListInfoChunk">ListInfoChunk Class</a><br /><a href="N_GSF_Media">GSF.Media Namespace</a><br />