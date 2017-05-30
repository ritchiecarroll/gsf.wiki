# RateLimiter.TryTakeToken Method 
 

Attempts to take a token from the rate limiter.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryTakeToken()
```

**VB**<br />
``` VB
Public Function TryTakeToken As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> TryTakeToken()
```

**F#**<br />
``` F#
member TryTakeToken : unit -> <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 

```

**JavaScript**<br />
``` JavaScript
function TryTakeToken();
```


#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a><br />true if token was successfully taken, False if all tokens were consumed.

## See Also


#### Reference
<a href="T_GSF_Threading_RateLimiter">RateLimiter Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />