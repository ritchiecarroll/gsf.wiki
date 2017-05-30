# RateLimiter Constructor 
 

Creates a <a href="T_GSF_Threading_RateLimiter">RateLimiter</a>

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public RateLimiter(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> tokensPerSecond = 10,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxTokensQueue = 10
)
```

**VB**<br />
``` VB
Public Sub New ( 
	Optional tokensPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a> = 10,
	Optional maxTokensQueue As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 10
)
```

**C++**<br />
``` C++
public:
RateLimiter(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> tokensPerSecond = 10, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxTokensQueue = 10
)
```

**F#**<br />
``` F#
new : 
        ?tokensPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        ?maxTokensQueue : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> 
(* Defaults:
        let _tokensPerSecond = defaultArg tokensPerSecond 10
        let _maxTokensQueue = defaultArg maxTokensQueue 10
*)
-> RateLimiter
```

**JavaScript**<br />
``` JavaScript
GSF.Threading.RateLimiter = function(tokensPerSecond, maxTokensQueue);
```


#### Parameters
&nbsp;<dl><dt>tokensPerSecond (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The number of tokens per second that can be generated. Must be greater than zero and less than 1 billion</dd><dt>maxTokensQueue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of tokens in the queue. Must be at least 1</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_RateLimiter">RateLimiter Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />