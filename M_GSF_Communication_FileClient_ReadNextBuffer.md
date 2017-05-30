# FileClient.ReadNextBuffer Method 
 

Reads next data buffer from the <a href="http://msdn2.microsoft.com/en-us/library/y0bs3w9t" target="_blank">FileStream</a>.

**Namespace:**&nbsp;<a href="N_GSF_Communication">GSF.Communication</a><br />**Assembly:**&nbsp;GSF.Communication (in GSF.Communication.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void ReadNextBuffer()
```

**VB**<br />
``` VB
Public Sub ReadNextBuffer
```

**C++**<br />
``` C++
public:
void ReadNextBuffer()
```

**F#**<br />
``` F#
member ReadNextBuffer : unit -> unit 

```

**JavaScript**<br />
``` JavaScript
function ReadNextBuffer();
```


## Exceptions
&nbsp;<table><tr><th>Exception</th><th>Condition</th></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>ReadNextBuffer() is called when <a href="T_GSF_Communication_FileClient">FileClient</a> is not connected.</td></tr><tr><td><a href="http://msdn2.microsoft.com/en-us/library/2asft85a" target="_blank">InvalidOperationException</a></td><td>ReadNextBuffer() is called when <a href="P_GSF_Communication_FileClient_ReceiveOnDemand">ReceiveOnDemand</a> is disabled.</td></tr></table>

## See Also


#### Reference
<a href="T_GSF_Communication_FileClient">FileClient Class</a><br /><a href="N_GSF_Communication">GSF.Communication Namespace</a><br />