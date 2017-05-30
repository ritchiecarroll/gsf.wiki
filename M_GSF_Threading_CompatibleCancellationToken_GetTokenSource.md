# CompatibleCancellationToken.GetTokenSource Method 
 

Gets a <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> associated with this <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> GetTokenSource()
```

**VB**<br />
``` VB
Public Function GetTokenSource As <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a>^ GetTokenSource()
```

**F#**<br />
``` F#
member GetTokenSource : unit -> <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> 

```

**JavaScript**<br />
``` JavaScript
function GetTokenSource();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/dd321629" target="_blank">CancellationTokenSource</a> associated with this <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a>.

## Remarks
This function will return `null` when the <a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken</a> was created from an existing system cancellation token and not its source or a GSF cancellation token.

## See Also


#### Reference
<a href="T_GSF_Threading_CompatibleCancellationToken">CompatibleCancellationToken Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />