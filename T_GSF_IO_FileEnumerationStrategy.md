# FileEnumerationStrategy Enumeration
 

Defines strategies for enumerating files in the watch directories.

**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum FileEnumerationStrategy
```

**VB**<br />
``` VB
Public Enumeration FileEnumerationStrategy
```

**C++**<br />
``` C++
public enum class FileEnumerationStrategy
```

**F#**<br />
``` F#
type FileEnumerationStrategy
```

**JavaScript**<br />
``` JavaScript
GSF.IO.FileEnumerationStrategy = function();
GSF.IO.FileEnumerationStrategy.createEnum('GSF.IO.FileEnumerationStrategy', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.IO.FileEnumerationStrategy.Sequential">**Sequential**</td><td>0</td><td>Enumerate all files sequentially.</td></tr><tr><td /><td target="F:GSF.IO.FileEnumerationStrategy.ParallelWatchDirectories">**ParallelWatchDirectories**</td><td>1</td><td>Enumerates the watch directories in parallel, but subdirectories are processed sequentially.</td></tr><tr><td /><td target="F:GSF.IO.FileEnumerationStrategy.ParallelSubdirectories">**ParallelSubdirectories**</td><td>2</td><td>Enumerates every directory, including subdirectories, in parallel.</td></tr><tr><td /><td target="F:GSF.IO.FileEnumerationStrategy.None">**None**</td><td>3</td><td>Does not enumerate directories, relying only on the file watcher to handle file processing events.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />