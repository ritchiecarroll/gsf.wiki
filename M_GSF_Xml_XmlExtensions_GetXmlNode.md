# XmlExtensions.GetXmlNode Method (XmlDocument, String)
 

Gets an XML node from given path, creating the entire path if it does not exist.

**Namespace:**&nbsp;<a href="N_GSF_Xml">GSF.Xml</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a> GetXmlNode(
	this <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a> xmlDoc,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> xpath
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Function GetXmlNode ( 
	xmlDoc As <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a>,
	xpath As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
) As <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a>
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a>^ GetXmlNode(
	<a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a>^ xmlDoc, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ xpath
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member GetXmlNode : 
        xmlDoc : <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a> * 
        xpath : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a> 

```

**JavaScript**<br />
``` JavaScript
GSF.Xml.XmlExtensions.GetXmlNode = function(xmlDoc, xpath);
```


#### Parameters
&nbsp;<dl><dt>xmlDoc</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">System.Xml.XmlDocument</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a> to query.</dd><dt>xpath</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />A <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> xpath query.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a><br />An <a href="http://msdn2.microsoft.com/en-us/library/bxz4hfh3" target="_blank">XmlNode</a> corresponding to the xpath query.

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/6kza7w4k" target="_blank">XmlDocument</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## Remarks
This overload just allows the start of the given XML document by using its root element.

## See Also


#### Reference
<a href="T_GSF_Xml_XmlExtensions">XmlExtensions Class</a><br /><a href="Overload_GSF_Xml_XmlExtensions_GetXmlNode">GetXmlNode Overload</a><br /><a href="N_GSF_Xml">GSF.Xml Namespace</a><br />