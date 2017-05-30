# SerialClient.ConnectAsync Method 
 

Connects the <a href="T_GSF_Communication_SerialClient">SerialClient</a> to the <a href="http://msdn2.microsoft.com/en-us/library/30swa673" target="_blank">SerialPort</a> asynchronously.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> ConnectAsync()
```

**VB**<br />
``` VB
Public Overrides Function ConnectAsync As <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>
```

**C++**<br />
``` C++
public:
virtual <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a>^ ConnectAsync() override
```

**F#**<br />
``` F#
abstract ConnectAsync : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 
override ConnectAsync : unit -> <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> 
```

**JavaScript**<br />
``` JavaScript
function ConnectAsync();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a><br /><a href="http://msdn2.microsoft.com/en-us/library/9f7e54k1" target="_blank">WaitHandle</a> for the asynchronous operation.

#### Implements
<a href="M_GSF_Communication_IClient_ConnectAsync">IClient.ConnectAsync()</a><br />

## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>Attempt is made to connect the <a href="T_GSF_Communication_SerialClient">SerialClient</a> when it is connected.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_SerialClient">SerialClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />