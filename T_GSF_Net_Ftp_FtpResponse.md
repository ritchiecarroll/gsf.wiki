# FtpResponse Class
 

Defines a FTP response.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Net.Ftp.FtpResponse<br />
**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class FtpResponse
```

**VB**<br />
``` VB
Public Class FtpResponse
```

**C++**<br />
``` C++
public ref class FtpResponse
```

**F#**<br />
``` F#
type FtpResponse =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Ftp.FtpResponse = function();

Type.createClass(
	'GSF.Net.Ftp.FtpResponse');
```

The FtpResponse type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpResponse_Code">Code</a></td><td>
Gets FTP response code.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpResponse_Message">Message</a></td><td>
Gets FTP response message.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpResponse_Respones">Respones</a></td><td>
Gets FTP response queue.</td></tr></table>&nbsp;
<a href="#ftpresponse-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#ftpresponse-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_ClosingDataChannel">ClosingDataChannel</a></td><td>
FTP response code for closing data channel.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_DataChannelOpenedTransferStart">DataChannelOpenedTransferStart</a></td><td>
FTP response code for data channel opened, transfer start.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_EnterPassiveMode">EnterPassiveMode</a></td><td>
FTP response code for enter passive mode.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_FileOkBeginOpenDataChannel">FileOkBeginOpenDataChannel</a></td><td>
FTP response code for file OK, begin open data channel.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_InvalidCode">InvalidCode</a></td><td>
FTP response code for invalid code.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_RequestFileActionComplete">RequestFileActionComplete</a></td><td>
FTP response code for request file action complete.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_RequestFileActionPending">RequestFileActionPending</a></td><td>
FTP response code for request file action pending.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_ServiceReady">ServiceReady</a></td><td>
FTP response code for service ready.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_ServiceUnavailable">ServiceUnavailable</a></td><td>
FTP response code for service unavailable.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_TransferAborted">TransferAborted</a></td><td>
FTP response code for transfer aborted.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_UserAcceptedWaitingPass">UserAcceptedWaitingPass</a></td><td>
FTP response code for user accepted waiting pass.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_Net_Ftp_FtpResponse_UserLoggedIn">UserLoggedIn</a></td><td>
FTP response code for user logged in.</td></tr></table>&nbsp;
<a href="#ftpresponse-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#ftpresponse-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />