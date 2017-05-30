# FtpExceptionBase.GetObjectData Method 
 

Derserializes the <a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase</a>.

**Namespace:**&nbsp;<a href="N_GSF_Net_Ftp">GSF.Net.Ftp</a><br />**Assembly:**&nbsp;GSF.Net (in GSF.Net.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void GetObjectData(
	<a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> info,
	<a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> context
)
```

**VB**<br />
``` VB
Public Overrides Sub GetObjectData ( 
	info As <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a>,
	context As <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a>
)
```

**C++**<br />
``` C++
public:
virtual void GetObjectData(
	<a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a>^ info, 
	<a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> context
) override
```

**F#**<br />
``` F#
abstract GetObjectData : 
        info : <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> * 
        context : <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> -> unit 
override GetObjectData : 
        info : <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> * 
        context : <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function GetObjectData(info, context);
```


#### Parameters
&nbsp;<dl><dt>info</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">System.Runtime.Serialization.SerializationInfo</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/a9b6042e" target="_blank">SerializationInfo</a> to populate with data.</dd><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">System.Runtime.Serialization.StreamingContext</a><br />The destination <a href="http://msdn2.microsoft.com/en-us/library/t16abws5" target="_blank">StreamingContext</a> for this serialization.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/27cxsdk6" target="_blank">ISerializable.GetObjectData(SerializationInfo, StreamingContext)</a><br /><a href="http://msdn2.microsoft.com/en-us/library/854b9522" target="_blank">_Exception.GetObjectData(SerializationInfo, StreamingContext)</a><br />

## See Also


#### Reference
<a href="T_GSF_Net_Ftp_FtpExceptionBase">FtpExceptionBase Class</a><br /><a href="N_GSF_Net_Ftp">GSF.Net.Ftp Namespace</a><br />