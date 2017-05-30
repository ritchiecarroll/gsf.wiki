# MethodInfoExtensions.CreateFunc(*T1*, *T2*, *T3*, *TResult*) Method (MethodInfo)
 

Turns a <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> into a <a href="http://msdn2.microsoft.com/en-us/library/bb534960" target="_blank">Func(TResult)</a> that can be called with objects of the specified type.

**Namespace:**&nbsp;<a href="N_GSF_Reflection">GSF.Reflection</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bb534303" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, T1, T2, T3, TResult> CreateFunc<T1, T2, T3, TResult>(
	this <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> method
)

```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function CreateFunc(Of T1, T2, T3, TResult) ( 
	method As <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bb534303" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, T1, T2, T3, TResult)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
generic<typename T1, typename T2, typename T3, typename TResult>
static <a href="http://msdn2.microsoft.com/en-us/library/bb534303" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^, T1, T2, T3, TResult>^ CreateFunc(
	<a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a>^ method
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member CreateFunc : 
        method : <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a> -> <a href="http://msdn2.microsoft.com/en-us/library/bb534303" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, 'T1, 'T2, 'T3, 'TResult> 

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>method</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">System.Reflection.MethodInfo</a><br />the method that should be compiled.</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>T1</dt><dd>\[Missing <typeparam name="T1"/> documentation for "M:GSF.Reflection.MethodInfoExtensions.CreateFunc``4(System.Reflection.MethodInfo)"\]</dd><dt>T2</dt><dd>\[Missing <typeparam name="T2"/> documentation for "M:GSF.Reflection.MethodInfoExtensions.CreateFunc``4(System.Reflection.MethodInfo)"\]</dd><dt>T3</dt><dd>\[Missing <typeparam name="T3"/> documentation for "M:GSF.Reflection.MethodInfoExtensions.CreateFunc``4(System.Reflection.MethodInfo)"\]</dd><dt>TResult</dt><dd>\[Missing <typeparam name="TResult"/> documentation for "M:GSF.Reflection.MethodInfoExtensions.CreateFunc``4(System.Reflection.MethodInfo)"\]</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534303" target="_blank">Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>, *T1*, *T2*, *T3*, *TResult*)<br />The compiled method.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/1wa35kh5" target="_blank">MethodInfo</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Reflection_MethodInfoExtensions">MethodInfoExtensions Class</a><br /><a href="Overload_GSF_Reflection_MethodInfoExtensions_CreateFunc">CreateFunc Overload</a><br /><a href="N_GSF_Reflection">GSF.Reflection Namespace</a><br />