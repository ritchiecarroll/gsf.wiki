# FtpClient Class
 

Represents a FTP session.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">System.MarshalByRefObject</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">System.ComponentModel.Component</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.Net.Ftp.FtpClient<br />
**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(FtpClient))]
[<a href="http://msdn2.microsoft.com/en-us/library/6tbassey" target="_blank">DefaultPropertyAttribute</a>("Server")]
[<a href="http://msdn2.microsoft.com/en-us/library/cdx1c3yt" target="_blank">DefaultEventAttribute</a>("FileTransferProgress")]
public class FtpClient : <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(GetType(FtpClient))>
<<a href="http://msdn2.microsoft.com/en-us/library/6tbassey" target="_blank">DefaultPropertyAttribute</a>("Server")>
<<a href="http://msdn2.microsoft.com/en-us/library/cdx1c3yt" target="_blank">DefaultEventAttribute</a>("FileTransferProgress")>
Public Class FtpClient
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(FtpClient))]
[<a href="http://msdn2.microsoft.com/en-us/library/6tbassey" target="_blank">DefaultPropertyAttribute</a>(L"Server")]
[<a href="http://msdn2.microsoft.com/en-us/library/cdx1c3yt" target="_blank">DefaultEventAttribute</a>(L"FileTransferProgress")]
public ref class FtpClient : public <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/033xedsw" target="_blank">ToolboxBitmapAttribute</a>(typeof(FtpClient))>]
[<<a href="http://msdn2.microsoft.com/en-us/library/6tbassey" target="_blank">DefaultPropertyAttribute</a>("Server")>]
[<<a href="http://msdn2.microsoft.com/en-us/library/cdx1c3yt" target="_blank">DefaultEventAttribute</a>("FileTransferProgress")>]
type FtpClient =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Net.Ftp.FtpClient = function();

Type.createClass(
	'GSF.Net.Ftp.FtpClient',
	<a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>);
```

The FtpClient type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient__ctor">FtpClient()</a></td><td>
Constructs a new FTP session using the default settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient__ctor_1">FtpClient(Boolean)</a></td><td>
Constructs a new FTP session using the specified settings.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient__ctor_2">FtpClient(IContainer)</a></td><td>
Initializes a new instance of the FtpClient class.</td></tr></table>&nbsp;
<a href="#ftpclient-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_ActiveAddress">ActiveAddress</a></td><td>
Gets or sets the IP address to send with the PORT command.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/w2kf6w79" target="_blank">CanRaiseEvents</a></td><td>
Gets a value indicating whether the component can raise an event.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_CaseInsensitive">CaseInsensitive</a></td><td>
Gets or sets FTP case sensitivity of file and directory names.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3c1xtx35" target="_blank">Container</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/z7xdfy67" target="_blank">IContainer</a> that contains the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_ControlChannel">ControlChannel</a></td><td>
Gets the current FTP control channel.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_CurrentDirectory">CurrentDirectory</a></td><td>
Gets or sets current FTP session directory.</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c58hb4bw" target="_blank">DesignMode</a></td><td>
Gets a value that indicates whether the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is currently in design mode.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected property](media/protproperty.gif "Protected property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/xe4ht2sc" target="_blank">Events</a></td><td>
Gets the list of event handlers that are attached to this <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_IsBusy">IsBusy</a></td><td>
Returns true if FTP session is currently busy.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_IsConnected">IsConnected</a></td><td>
Returns true if FTP session is currently connected.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_MaxActivePort">MaxActivePort</a></td><td>
Gets or sets the maximum value in the range of ports used when listening for connections in active mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_MinActivePort">MinActivePort</a></td><td>
Gets or sets the minimum value in the range of ports used when listening for connections in active mode.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_Passive">Passive</a></td><td>
Gets or sets the passive/active mode of the server.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_Port">Port</a></td><td>
Gets or sets FTP server port to use, defaults to 21.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_RootDirectory">RootDirectory</a></td><td>
Gets FTP session root directory entry.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_Server">Server</a></td><td>
Gets or sets FTP server name (DNS name or IP).</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/1fycyexx" target="_blank">Site</a></td><td>
Gets or sets the <a href="http://msdn2.microsoft.com/en-us/library/bafktt51" target="_blank">ISite</a> of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_Timeout">Timeout</a></td><td>
Gets or sets the timeout, in milliseconds, for read and write operations, defaults to 30 seconds.</td></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Net_Ftp_FtpClient_WaitLockTimeout">WaitLockTimeout</a></td><td>
Gets or sets maximum number of seconds to wait for read lock for files to be uploaded. Defaults to 10 seconds.</td></tr></table>&nbsp;
<a href="#ftpclient-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient_AbortTransfer">AbortTransfer</a></td><td>
Aborts current file transfer.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient_Close">Close</a></td><td>
Closes current FTP session.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient_Connect">Connect</a></td><td>
Connects to FTP server using specified credentials.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2ch65xad" target="_blank">CreateObjRef</a></td><td>
Creates an object that contains all the relevant information required to generate a proxy used to communicate with a remote object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a></td><td>
Releases all resources used by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_Net_Ftp_FtpClient_Dispose">Dispose(Boolean)</a></td><td>
Releases the unmanaged resources used by the FtpClient object and optionally releases the managed resources.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/d9yzd5cx" target="_blank">Component.Dispose(Boolean)</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/az5741fh" target="_blank">Finalize</a></td><td>
Releases unmanaged resources and performs other cleanup operations before the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/c6y7316f" target="_blank">GetLifetimeService</a></td><td>
Retrieves the current lifetime service object that controls the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6szz9afc" target="_blank">GetService</a></td><td>
Returns an object that represents a service provided by the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a> or by its <a href="http://msdn2.microsoft.com/en-us/library/bxa2xz9d" target="_blank">Container</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zwt5tzck" target="_blank">InitializeLifetimeService</a></td><td>
Obtains a lifetime service object to control the lifetime policy for this instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone()</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ms131262" target="_blank">MemberwiseClone(Boolean)</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a> object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/w4302s1f" target="_blank">MarshalByRefObject</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Net_Ftp_FtpClient_SetCurrentDirectory">SetCurrentDirectory</a></td><td>
Changes the current FTP session directory to the specified path.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/z819d1t5" target="_blank">ToString</a></td><td>
Returns a <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> containing the name of the <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>, if any. This method should not be overridden.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr></table>&nbsp;
<a href="#ftpclient-class">Back to Top</a>

## Events
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpClient_BeginFileTransfer">BeginFileTransfer</a></td><td>
Raised when file transfer begins.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpClient_CommandSent">CommandSent</a></td><td>
Raised when FTP command has been sent.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="http://msdn2.microsoft.com/en-us/library/adz0f023" target="_blank">Disposed</a></td><td>
Occurs when the component is disposed by a call to the <a href="http://msdn2.microsoft.com/en-us/library/3cc9y48w" target="_blank">Dispose()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/9wbadbce" target="_blank">Component</a>.)</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpClient_EndFileTransfer">EndFileTransfer</a></td><td>
Raised when file transfer completes.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpClient_FileTransferNotification">FileTransferNotification</a></td><td>
Raised when ansynchronous file transfer process has completed (success or failure).</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpClient_FileTransferProgress">FileTransferProgress</a></td><td>
Raised as file transfer is progressing.</td></tr><tr><td>![Public event](media/pubevent.gif "Public event")</td><td><a href="E_GSF_Net_Ftp_FtpClient_ResponseReceived">ResponseReceived</a></td><td>
Raised when FTP response has been received.</td></tr></table>&nbsp;
<a href="#ftpclient-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#ftpclient-class">Back to Top</a>

## Remarks
Creates a client connection to an FTP server for uploading or downloading files.

## See Also


#### Reference
<a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />