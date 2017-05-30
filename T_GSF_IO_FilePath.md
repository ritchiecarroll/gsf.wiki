# FilePath Class
 

Contains File and Path manipulation methods.

Contains File and Path manipulation methods.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.IO.FilePath<br />
**Namespace:**&nbsp;<a href="N_GSF_IO">GSF.IO</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class FilePath
```

**VB**<br />
``` VB
Public NotInheritable Class FilePath
```

**C++**<br />
``` C++
public ref class FilePath abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type FilePath =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.IO.FilePath = function();

Type.createClass(
	'GSF.IO.FilePath');
```

The FilePath type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_AddPathSuffix">AddPathSuffix</a></td><td>
Makes sure path is suffixed with standard <a href="http://msdn2.microsoft.com/en-us/library/12hzbdxy" target="_blank">DirectorySeparatorChar</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_ConnectToNetworkShare">ConnectToNetworkShare</a></td><td>
Connects to a network share with the specified user's credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_DisconnectFromNetworkShare">DisconnectFromNetworkShare(String)</a></td><td>
Disconnects the specified network share.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_DisconnectFromNetworkShare_1">DisconnectFromNetworkShare(String, Boolean)</a></td><td>
Disconnects the specified network share.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_DropPathRoot">DropPathRoot</a></td><td>
Remove any path root present in the path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_EnumerateDirectories">EnumerateDirectories</a></td><td>
Returns an enumerable collection of file names that match a search pattern in a specified path, and optionally searches subdirectories.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_EnumerateFiles">EnumerateFiles</a></td><td>
Returns an enumerable collection of file names that match a search pattern in a specified path, and optionally searches subdirectories.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetAbsolutePath">GetAbsolutePath</a></td><td>
Gets the absolute file path for the specified file name or relative file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetApplicationDataFolder">GetApplicationDataFolder</a></td><td>
Gets the path to the folder where data related to the current application can be stored.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetAvailableFreeSpace">GetAvailableFreeSpace</a></td><td>
Tries to get the free space values for a given path. This path can be a network share or a mount point.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetCommonApplicationDataFolder">GetCommonApplicationDataFolder</a></td><td>
Gets the path to the folder where data related to the current application can be stored as well as shared among different users.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetDirectories">GetDirectories</a></td><td>
Returns the names of the subdirectories (including their paths) that match the specified search pattern in the specified directory, and optionally searches subdirectories.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetDirectoryName">GetDirectoryName</a></td><td>
Gets the directory information from the specified file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetExtension">GetExtension</a></td><td>
Gets the extension from the specified file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFileLength">GetFileLength</a></td><td>
Gets the size of the specified file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFileList">GetFileList</a></td><td>
Gets a list of files under the specified path. Search wildcard pattern (c:\Data\*.dat) can be used for including only the files matching the pattern or path wildcard pattern (c:\Data\*\*.dat) to indicate the inclusion of files under all subdirectories in the list.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFileLock__1">GetFileLock(T)</a></td><td>
Gets a lock on the file using the given lock function.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFileName">GetFileName</a></td><td>
Gets the file name and extension from the specified file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFileNameWithoutExtension">GetFileNameWithoutExtension</a></td><td>
Gets the file name without extension from the specified file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFilePatternRegularExpression">GetFilePatternRegularExpression</a></td><td>
Gets a regular expression pattern that simulates wildcard matching for filenames (wildcards are defined as '*' or '?' characters).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetFiles">GetFiles</a></td><td>
Returns the names of files (including their paths) that match the specified search pattern in the specified directory, using a value to determine whether to search subdirectories.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetLastDirectoryName">GetLastDirectoryName</a></td><td>
Gets the last directory name from a file path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetUniqueFilePath">GetUniqueFilePath</a></td><td>
Gets a unique file path for the given file by checking for name collisions and adding a sequence number to the end of the file name if there is a collision.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetUniqueFilePathWithBinarySearch">GetUniqueFilePathWithBinarySearch</a></td><td>
Gets a unique file path for the given file by checking for name collisions and adding a sequence number to the end of the file name if there is a collision.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetValidFileName">GetValidFileName</a></td><td>
Gets a valid file name by replacing invalid file name characters with *replaceWithCharacter*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_GetValidFilePath">GetValidFilePath</a></td><td>
Gets a valid file path by replacing invalid file or directory name characters with *replaceWithCharacter*.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_InApplicationPath">InApplicationPath</a></td><td>
Determines if the specified *filePath* is contained with the current executable path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_IsFilePatternMatch">IsFilePatternMatch(String, String, Boolean)</a></td><td>
Determines whether the specified file name matches the given file spec (wildcards are defined as '*' or '?' characters).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_IsFilePatternMatch_1">IsFilePatternMatch(String[], String, Boolean)</a></td><td>
Determines whether the specified file name matches any of the given file specs (wildcards are defined as '*' or '?' characters).</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_IsValidFileName">IsValidFileName</a></td><td>
Determines if the specified file name and path is valid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_RemovePathSuffix">RemovePathSuffix</a></td><td>
Makes sure path is not suffixed with <a href="http://msdn2.microsoft.com/en-us/library/12hzbdxy" target="_blank">DirectorySeparatorChar</a> or <a href="http://msdn2.microsoft.com/en-us/library/ytkx7x94" target="_blank">AltDirectorySeparatorChar</a>.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_TrimFileName">TrimFileName</a></td><td>
Returns a file name, for display purposes, of the specified length using "..." to indicate a longer name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_TryGetReadLock">TryGetReadLock</a></td><td>
Attempts to get read access on a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_TryGetReadLockExclusive">TryGetReadLockExclusive</a></td><td>
Attempts to get read access on a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_TryGetWriteLock">TryGetWriteLock</a></td><td>
Attempts to get write access on a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_ValidatePathName">ValidatePathName</a></td><td>
Ensures the supplied path name is valid.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitForReadLock">WaitForReadLock(String)</a></td><td>
Waits for the default duration (5 seconds) for read access on a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitForReadLock_1">WaitForReadLock(String, Double)</a></td><td>
Waits for read access on a file for the specified number of seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitForReadLockExclusive">WaitForReadLockExclusive(String)</a></td><td>
Waits for the default duration (5 seconds) for read access on a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitForReadLockExclusive_1">WaitForReadLockExclusive(String, Double)</a></td><td>
Waits for read access on a file for the specified number of seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitForWriteLock">WaitForWriteLock(String)</a></td><td>
Waits for the default duration (5 seconds) for write access on a file.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitForWriteLock_1">WaitForWriteLock(String, Double)</a></td><td>
Waits for write access on a file for the specified number of seconds.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitTillExists">WaitTillExists(String)</a></td><td>
Waits for the default duration (5 seconds) for a file to exist.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_IO_FilePath_WaitTillExists_1">WaitTillExists(String, Double)</a></td><td>
Waits for a file to exist for the specified number of seconds.</td></tr></table>&nbsp;
<a href="#filepath-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_IO">GSF.IO Namespace</a><br />