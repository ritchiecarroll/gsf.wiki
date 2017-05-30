# XmlExtensions.TransformAll Method (XDocument, XName, Func(XElement, Int32, Object))
 

Transforms all elements in the given document matching the given *name* using the given *selector* function to perform the transformation.

**Namespace:**&nbsp;<a href="N_GSF_Xml">GSF.Xml</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void TransformAll(
	this <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> document,
	<a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">XName</a> name,
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> selector
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub TransformAll ( 
	document As <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>,
	name As <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">XName</a>,
	selector As <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a>(Of <a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void TransformAll(
	<a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>^ document, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">XName</a>^ name, 
	<a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>^, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>^>^ selector
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member TransformAll : 
        document : <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a> * 
        name : <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">XName</a> * 
        selector : <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">Func</a><<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Xml.XmlExtensions.TransformAll = function(document, name, selector);
```


#### Parameters
&nbsp;<dl><dt>document</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">System.Xml.Linq.XDocument</a><br />The document to be modified.</dd><dt>name</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb347810" target="_blank">System.Xml.Linq.XName</a><br />The name of the elements to be transformed.</dd><dt>selector</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/bb534647" target="_blank">System.Func</a>(<a href="http://msdn2.microsoft.com/en-us/library/bb340098" target="_blank">XElement</a>, <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Int32</a>, <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>)<br />The function that defines the transformation.</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/bb345449" target="_blank">XDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Xml_XmlExtensions">XmlExtensions Class</a><br /><a href="Overload_GSF_Xml_XmlExtensions_TransformAll">TransformAll Overload</a><br /><a href="N_GSF_Xml">GSF.Xml Namespace</a><br />