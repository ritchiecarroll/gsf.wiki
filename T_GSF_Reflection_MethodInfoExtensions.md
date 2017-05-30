# MethodInfoExtensions Class
 

Defines extensions methods related to <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.Reflection.MethodInfoExtensions<br />
**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class MethodInfoExtensions
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public NotInheritable Class MethodInfoExtensions
```

**C++**<br />
``` C++
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
public ref class MethodInfoExtensions abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
type MethodInfoExtensions =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.Reflection.MethodInfoExtensions = function();

Type.createClass(
	'GSF.Reflection.MethodInfoExtensions');
```


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateAction">CreateAction(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into an <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateAction__1">CreateAction(T1)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into an <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateAction__2">CreateAction(T1, T2)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into an <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateAction__3">CreateAction(T1, T2, T3)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into an <a href="http://msdn2.microsoft.com/en-us/library/bb534741" target="_blank">Action</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateFunc__1">CreateFunc(TResult)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into a <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateFunc__2">CreateFunc(T1, TResult)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into a <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateFunc__3">CreateFunc(T1, T2, TResult)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into a <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> that can be called with objects of the specified type.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_Reflection_MethodInfoExtensions_CreateFunc__4">CreateFunc(T1, T2, T3, TResult)(MethodInfo)</a></td><td>
Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into a <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> that can be called with objects of the specified type.</td></tr></table>&nbsp;
<a href="#methodinfoextensions-class">Back to Top</a>

## Remarks
Many of these functions help generate compiled IL code that can execute a method of a class.

## See Also


#### Reference
<a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />