# IniFileNameEditor Class
 

INI file name browser used with BPA PDCstream <a href="T_GSF_PhasorProtocols_BPAPDCstream_ConnectionParameters">ConnectionParameters</a>.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">System.Drawing.Design.UITypeEditor</a><br />&nbsp;&nbsp;&nbsp;&nbsp;<a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">System.Windows.Forms.Design.FileNameEditor</a><br />&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;GSF.PhasorProtocols.BPAPDCstream.IniFileNameEditor<br />
**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public class IniFileNameEditor : <a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>
```

**VB**<br />
``` VB
Public Class IniFileNameEditor
	Inherits <a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>
```

**C++**<br />
``` C++
public ref class IniFileNameEditor : public <a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>
```

**F#**<br />
``` F#
type IniFileNameEditor =  
    class
        inherit <a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>
    end
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.BPAPDCstream.IniFileNameEditor = function();

Type.createClass(
	'GSF.PhasorProtocols.BPAPDCstream.IniFileNameEditor',
	<a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>);
```

The IniFileNameEditor type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_IniFileNameEditor__ctor">IniFileNameEditor</a></td><td>
Initializes a new instance of the IniFileNameEditor class</td></tr></table>&nbsp;
<a href="#inifilenameeditor-class">Back to Top</a>

## Properties
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public property](media/pubproperty.gif "Public property")</td><td><a href="http://msdn2.microsoft.com/en-us/library/6kks4fhw" target="_blank">IsDropDownResizable</a></td><td>
Gets a value indicating whether drop-down editors should be resizable by the user.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr></table>&nbsp;
<a href="#inifilenameeditor-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2z11414w" target="_blank">EditValue(IServiceProvider, Object)</a></td><td>
Edits the value of the specified object using the editor style indicated by the <a href="http://msdn2.microsoft.com/en-us/library/tcy8b8za" target="_blank">GetEditStyle()</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/2e3y508b" target="_blank">EditValue(ITypeDescriptorContext, IServiceProvider, Object)</a></td><td>
Edits the specified object using the editor style provided by the <a href="http://msdn2.microsoft.com/en-us/library/ex936f7b" target="_blank">GetEditStyle(ITypeDescriptorContext)</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/bsc2ak47" target="_blank">Equals</a></td><td>
Determines whether the specified object is equal to the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/4k87zsw7" target="_blank">Finalize</a></td><td>
Allows an object to try to free resources and perform other cleanup operations before it is reclaimed by garbage collection.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/tcy8b8za" target="_blank">GetEditStyle()</a></td><td>
Gets the editor style used by the <a href="http://msdn2.microsoft.com/en-us/library/2z11414w" target="_blank">EditValue(IServiceProvider, Object)</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/ex936f7b" target="_blank">GetEditStyle(ITypeDescriptorContext)</a></td><td>
Gets the editing style used by the <a href="http://msdn2.microsoft.com/en-us/library/2e3y508b" target="_blank">EditValue(ITypeDescriptorContext, IServiceProvider, Object)</a> method.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/cbb38b04" target="_blank">FileNameEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/zdee4b3y" target="_blank">GetHashCode</a></td><td>
Serves as the default hash function.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/hcc0bt1h" target="_blank">GetPaintValueSupported()</a></td><td>
Indicates whether this editor supports painting a representation of an object's value.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/3h427xby" target="_blank">GetPaintValueSupported(ITypeDescriptorContext)</a></td><td>
Indicates whether the specified context supports painting a representation of an object's value within the specified context.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/dfwy45w9" target="_blank">GetType</a></td><td>
Gets the <a href="http://msdn2.microsoft.com/en-us/library/42892f65" target="_blank">Type</a> of the current instance.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_GSF_PhasorProtocols_BPAPDCstream_IniFileNameEditor_InitializeDialog">InitializeDialog</a></td><td>
Initializes the open file dialog when it is created.
 (Overrides <a href="http://msdn2.microsoft.com/en-us/library/z8fx9ba6" target="_blank">FileNameEditor.InitializeDialog(OpenFileDialog)</a>.)</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/57ctke0a" target="_blank">MemberwiseClone</a></td><td>
Creates a shallow copy of the current <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/aahy196s" target="_blank">PaintValue(PaintValueEventArgs)</a></td><td>
Paints a representation of the value of an object using the specified <a href="http://msdn2.microsoft.com/en-us/library/ty527cas" target="_blank">PaintValueEventArgs</a>.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/8zxyaast" target="_blank">PaintValue(Object, Graphics, Rectangle)</a></td><td>
Paints a representation of the value of the specified object to the specified canvas.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/92s1974b" target="_blank">UITypeEditor</a>.)</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="http://msdn2.microsoft.com/en-us/library/7bxwbwt2" target="_blank">ToString</a></td><td>
Returns a string that represents the current object.
 (Inherited from <a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">Object</a>.)</td></tr></table>&nbsp;
<a href="#inifilenameeditor-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault">GetEnumValueOrDefault(Type, Object)</a></td><td>Overloaded.  
Gets the enumeration constant for value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_GSF_EnumExtensions_GetEnumValueOrDefault__1">GetEnumValueOrDefault(T)(Object)</a></td><td>Overloaded.  
Gets the enumeration constant for this value, if defined in the enumeration, or a default value.
 (Defined by <a href="T_GSF_EnumExtensions">EnumExtensions</a>.)</td></tr></table>&nbsp;
<a href="#inifilenameeditor-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PhasorProtocols_BPAPDCstream">GSF.PhasorProtocols.BPAPDCstream Namespace</a><br />