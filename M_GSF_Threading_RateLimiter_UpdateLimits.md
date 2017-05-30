# RateLimiter.UpdateLimits Method 
 

Updates the limits associated with this rate limiter. Note, after this update, the tokens will be completely resupplied.

**Namespace:**&nbsp;<a href="N_GSF_Threading">GSF.Threading</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void UpdateLimits(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> tokensPerSecond,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxTokensQueue
)
```

**VB**<br />
``` VB
Public Sub UpdateLimits ( 
	tokensPerSecond As <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">Double</a>,
	maxTokensQueue As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>
)
```

**C++**<br />
``` C++
public:
void UpdateLimits(
	<a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">double</a> tokensPerSecond, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxTokensQueue
)
```

**F#**<br />
``` F#
member UpdateLimits : 
        tokensPerSecond : <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">float</a> * 
        maxTokensQueue : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
function UpdateLimits(tokensPerSecond, maxTokensQueue);
```


#### Parameters
&nbsp;<dl><dt>tokensPerSecond</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/643eft0t" target="_blank">System.Double</a><br />The number of tokens per second that can be generated. Must be greater than zero and less than 1 billion</dd><dt>maxTokensQueue</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />The maximum number of tokens in the queue. Must be at least 1</dd></dl>

## See Also


#### Reference
<a href="T_GSF_Threading_RateLimiter">RateLimiter Class</a><br /><a href="N_GSF_Threading">GSF.Threading Namespace</a><br />