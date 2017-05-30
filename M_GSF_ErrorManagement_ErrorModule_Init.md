# ErrorModule.Init Method 
 

Initializes the <a href="T_GSF_ErrorManagement_ErrorModule">ErrorModule</a> and prepares it to handle requests.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public void Init(
	<a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a> context
)
```

**VB**<br />
``` VB
Public Sub Init ( 
	context As <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a>
)
```

**C++**<br />
``` C++
public:
virtual void Init(
	<a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a>^ context
) sealed
```

**F#**<br />
``` F#
abstract Init : 
        context : <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a> -> unit 
override Init : 
        context : <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function Init(context);
```


#### Parameters
&nbsp;<dl><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">System.Web.HttpApplication</a><br />The <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a> to use for initialization.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/4fxtd0dz" target="_blank">IHttpModule.Init(HttpApplication)</a><br />

## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorModule">ErrorModule Class</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />