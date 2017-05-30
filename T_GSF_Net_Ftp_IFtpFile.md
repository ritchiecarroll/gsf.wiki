# IFtpFile Interface
 

Abstract representation of a FTP file or directory.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IFtpFile : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><IFtpFile>
```

**VB**<br />
``` VB
Public Interface IFtpFile
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(Of IFtpFile)
```

**C++**<br />
``` C++
public interface class IFtpFile : <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>, 
	<a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><IFtpFile^>
```

**F#**<br />
``` F#
type IFtpFile =  
    interface
        interface <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>
        interface <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a><IFtpFile>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Ftp.IFtpFile = function();
GSF.Net.Ftp.IFtpFile.createInterface('GSF.Net.Ftp.IFtpFile');
```

The IFtpFile type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_FullPath">FullPath</a></td><td>
Gets full path of file or directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_IsDirectory">IsDirectory</a></td><td>
Returns true if IFtpFile represents a directory, otherwise false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_IsFile">IsFile</a></td><td>
Returns true if IFtpFile represents a file, otherwise false.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_Name">Name</a></td><td>
Gets name of file or directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_Parent">Parent</a></td><td>
Gets parent directory of file or directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_Permission">Permission</a></td><td>
Gets or sets permission of file or directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_Size">Size</a></td><td>
Gets or sets size of file or directory.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_IFtpFile_Timestamp">Timestamp</a></td><td>
Gets or sets timestamp of file or directory.</td></tr></table>&nbsp;
<a href="#iftpfile-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4ah99705" target="_blank">CompareTo(Object)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/ey2t2ys5" target="_blank">IComparable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/43hc6wht" target="_blank">CompareTo(T)</a></td><td>
Compares the current instance with another object of the same type and returns an integer that indicates whether the current instance precedes, follows, or occurs in the same position in the sort order as the other object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/4d7sx9hd" target="_blank">IComparable</a>(IFtpFile).)</td></tr></table>&nbsp;
<a href="#iftpfile-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />