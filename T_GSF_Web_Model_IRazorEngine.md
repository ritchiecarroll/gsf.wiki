# IRazorEngine Interface
 

Defines an interface for <a href="T_GSF_Web_Model_RazorEngine_1">RazorEngine(TLanguage)</a> implementations.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public interface IRazorEngine : IRazorEngineService, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**VB**<br />
``` VB
Public Interface IRazorEngine
	Inherits IRazorEngineService, <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**C++**<br />
``` C++
public interface class IRazorEngine : IRazorEngineService, 
	<a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
```

**F#**<br />
``` F#
type IRazorEngine =  
    interface
        interface IRazorEngineService
        interface <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.Web.Model.IRazorEngine = function();
GSF.Web.Model.IRazorEngine.createInterface('GSF.Web.Model.IRazorEngine');
```

The IRazorEngine type exposes the following members.


## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="P_GSF_Web_Model_IRazorEngine_TemplatePath">TemplatePath</a></td><td>
Gets the template path defined for this IRazorEngine.</td></tr></table>&nbsp;
<a href="#irazorengine-interface">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>AddTemplate</td><td>
Adds a given template to the template manager as dynamic template.
 (Inherited from IRazorEngineService.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Compile</td><td>
Compiles the specified template and caches it.
 (Inherited from IRazorEngineService.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/es4s3w1d" target="_blank">Dispose</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/aax125c9" target="_blank">IDisposable</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>GetKey</td><td>
Gets a given key from the ITemplateManager implementation. See GetKey(String, ResolveType, ITemplateKey).
 (Inherited from IRazorEngineService.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>IsTemplateCached</td><td>
Checks if a given template is already cached.
 (Inherited from IRazorEngineService.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_Web_Model_IRazorEngine_PreCompile">PreCompile</a></td><td>
Kicks off a task to pre-compile Razor templates.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>Run</td><td>
Runs the given cached template.
 (Inherited from IRazorEngineService.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td>RunCompile</td><td>
Runs the given cached template. When the cache does not contain the template it will be compiled and cached beforehand.
 (Inherited from IRazorEngineService.)</td></tr></table>&nbsp;
<a href="#irazorengine-interface">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />