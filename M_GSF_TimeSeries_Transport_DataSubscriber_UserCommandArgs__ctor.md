# DataSubscriber.UserCommandArgs Constructor 
 

Creates a new instance of the <a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs</a> class.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public UserCommandArgs(
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command,
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response,
	<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] buffer,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**VB**<br />
``` VB
Public Sub New ( 
	command As <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a>,
	response As <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a>,
	buffer As <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">Byte</a>(),
	startIndex As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>,
	length As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
UserCommandArgs(
	<a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> command, 
	<a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> response, 
	array<<a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">unsigned char</a>>^ buffer, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> startIndex, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> length
)
```

**F#**<br />
``` F#
new : 
        command : <a href="T_GSF_TimeSeries_Transport_ServerCommand">ServerCommand</a> * 
        response : <a href="T_GSF_TimeSeries_Transport_ServerResponse">ServerResponse</a> * 
        buffer : <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">byte</a>[] * 
        startIndex : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        length : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> UserCommandArgs
```

**JavaScript**<br />
``` JavaScript
GSF.TimeSeries.Transport.UserCommandArgs = function(command, response, buffer, startIndex, length);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerCommand">GSF.TimeSeries.Transport.ServerCommand</a><br />The code for the user command.</dd><dt>response</dt><dd>Type: <a href="T_GSF_TimeSeries_Transport_ServerResponse">GSF.TimeSeries.Transport.ServerResponse</a><br />The code for the server's response.</dd><dt>buffer</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/yyb1w04y" target="_blank">System.Byte</a>[]<br />Buffer containing the message from the server.</dd><dt>startIndex</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Index into the buffer used to skip the header.</dd><dt>length</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The length of the message in the buffer, including the header.</dd></dl>

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Transport_DataSubscriber_UserCommandArgs">DataSubscriber.UserCommandArgs Class</a><br /><a href="N_GSF_TimeSeries_Transport">GSF.TimeSeries.Transport Namespace</a><br />