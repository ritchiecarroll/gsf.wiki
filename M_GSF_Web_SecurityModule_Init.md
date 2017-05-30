# SecurityModule.Init Method 
 

Initializes the <a href="T_GSF_Web_SecurityModule">SecurityModule</a>.

**Namespace:**&nbsp;<a href="N_GSF_Web">GSF.Web</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public virtual void Init(
	<a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a> context
)
```

**VB**<br />
``` VB
Public Overridable Sub Init ( 
	context As <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a>
)
```

**C++**<br />
``` C++
public:
virtual void Init(
	<a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a>^ context
)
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
&nbsp;<dl><dt>context</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">System.Web.HttpApplication</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/4wt3wttw" target="_blank">HttpApplication</a> object.</dd></dl>

#### Implements
<a href="http://msdn2.microsoft.com/en-us/library/4fxtd0dz" target="_blank">IHttpModule.Init(HttpApplication)</a><br />

## See Also


#### Reference
<a href="T_GSF_Web_SecurityModule">SecurityModule Class</a><br /><a href="N_GSF_Web">GSF.Web Namespace</a><br />