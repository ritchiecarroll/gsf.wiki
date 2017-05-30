# FtpDirectory Class
 

Represents a FTP directory.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Net.Ftp.FtpDirectory<br />
**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class FtpDirectory : <a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><FtpDirectory>
```

**VB**<br />
``` VB
Public Class FtpDirectory
	Implements <a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>, <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of <a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>), 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of FtpDirectory)
```

**C++**<br />
``` C++
public ref class FtpDirectory : <a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>^>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><FtpDirectory^>
```

**F#**<br />
``` F#
type FtpDirectory =  
    class
        interface <a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><<a href="T_GSF_Net_Ftp_IFtpFile">IFtpFile</a>>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><FtpDirectory>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Ftp.FtpDirectory = function();

Type.createClass(
	'GSF.Net.Ftp.FtpDirectory',
	null,
	<a href="T_GSF_Net_Ftp_IFtpFile">GSF.Net.Ftp.IFtpFile</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>,
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable`1</a>);
```

The FtpDirectory type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_CaseInsensitive">CaseInsensitive</a></td><td>
Gets or sets FTP case sensitivity of file and directory names.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_Files">Files</a></td><td>
Gets files of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_FullPath">FullPath</a></td><td>
Full path of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_IsDirectory">IsDirectory</a></td><td>
Returns true for directory entries.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_IsFile">IsFile</a></td><td>
Returns false for directory entries.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_Name">Name</a></td><td>
Name of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_Parent">Parent</a></td><td>
Gets parent directory of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_Permission">Permission</a></td><td>
Gets or sets permission of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_Size">Size</a></td><td>
Gets or sets size of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_SubDirectories">SubDirectories</a></td><td>
Gets sub directories of directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpDirectory_Timestamp">Timestamp</a></td><td>
Gets or sets timestamp of directory.</td></tr></table>&nbsp;
<a href="#ftpdirectory-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_BeginGetFile">BeginGetFile(String)</a></td><td>
Starts asynchronous remote file download from directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_BeginGetFile_1">BeginGetFile(String, String)</a></td><td>
Starts asynchronous remote file download from directory using alternate local filename.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_BeginPutFile">BeginPutFile(String)</a></td><td>
Starts asynchrnonous local file upload to directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_BeginPutFile_1">BeginPutFile(String, String)</a></td><td>
Starts asynchrnonous local file upload to directory using alternate name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_CompareTo">CompareTo</a></td><td>
Compares directory or file to another.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_CreateFile">CreateFile</a></td><td>
Creates a new zero-length remote file in directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_CreateFileStream">CreateFileStream</a></td><td>
Creates a new data stream for remote file in directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_Equals">Equals</a></td><td>
Determines if the two FtpDirectory objects are equal.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Object.Equals(Object)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_FindFile">FindFile</a></td><td>
Finds matching file name in directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_FindSubDirectory">FindSubDirectory</a></td><td>
Finds matching subdirectory name in directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_GetFile">GetFile(String)</a></td><td>
Downloads remote file from directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_GetFile_1">GetFile(String, String)</a></td><td>
Downloads remote file from directory using alternate local filename.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_GetHashCode">GetHashCode</a></td><td>
Generates hash code for this FtpDirectory.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">Object.GetHashCode()</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_PutFile">PutFile(String)</a></td><td>
Uploads local file to directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_PutFile_1">PutFile(String, String)</a></td><td>
Uploads local file to directory using alternate name.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_Refresh">Refresh</a></td><td>
Refreshes directory listing.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_RemoveFile">RemoveFile</a></td><td>
Removes file from directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_RemoveSubDir">RemoveSubDir</a></td><td>
Removes subdirectory from directory.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#ftpdirectory-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpDirectory_DirectoryListLineScan">DirectoryListLineScan</a></td><td>
Raised when new directory line is scanned.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpDirectory_DirectoryScanException">DirectoryScanException</a></td><td>
Raised when there is an exception scanning a directory.</td></tr></table>&nbsp;
<a href="#ftpdirectory-class">Back to Top</a>

## Operators
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_op_Equality">Equality</a></td><td>
Compares the two values for equality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_op_GreaterThan">GreaterThan</a></td><td>
Returns true if left value is greater than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_op_GreaterThanOrEqual">GreaterThanOrEqual</a></td><td>
Returns true if left value is greater than or equal to right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_op_Inequality">Inequality</a></td><td>
Compares the two values for inequality.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_op_LessThan">LessThan</a></td><td>
Returns true if left value is less than right value.</td></tr><tr><td>![Public operator](media/puboperator.gif "Public operator")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Net_Ftp_FtpDirectory_op_LessThanOrEqual">LessThanOrEqual</a></td><td>
Returns true if left value is less or equal to than right value.</td></tr></table>&nbsp;
<a href="#ftpdirectory-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#ftpdirectory-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />