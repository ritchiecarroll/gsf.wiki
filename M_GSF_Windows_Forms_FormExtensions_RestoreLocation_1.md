# FormExtensions.RestoreLocation Method (Form, String)
 

Restores the location of the specified windowsForm from the location information saved in the application configuration file.

**Namespace:**&nbsp;<a href="N_GSF_Windows_Forms">GSF.Windows.Forms</a><br />**Assembly:**&nbsp;GSF.Windows (in GSF.Windows.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static void RestoreLocation(
	this <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a> windowsForm,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> settingsCategory
)
```

**VB**<br />
``` VB
<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>
Public Shared Sub RestoreLocation ( 
	windowsForm As <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a>,
	settingsCategory As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
)
```

**C++**<br />
``` C++
public:
[<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>]
static void RestoreLocation(
	<a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a>^ windowsForm, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ settingsCategory
)
```

**F#**<br />
``` F#
[<<a href="http://msdn2.microsoft.com/en-us/library/bb504090" target="_blank">ExtensionAttribute</a>>]
static member RestoreLocation : 
        windowsForm : <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a> * 
        settingsCategory : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> -> unit 

```

**JavaScript**<br />
``` JavaScript
GSF.Windows.Forms.FormExtensions.RestoreLocation = function(windowsForm, settingsCategory);
```


#### Parameters
&nbsp;<dl><dt>windowsForm</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">System.Windows.Forms.Form</a><br />The Form whose location is to be restored.</dd><dt>settingsCategory</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Settings category used to persist form location information</dd></dl>

#### Usage Note
In Visual Basic and C#, you can call this method as an instance method on any object of type <a href="http://msdn2.microsoft.com/en-us/library/w4bcxb43" target="_blank">Form</a>. When you use instance method syntax to call this method, omit the first parameter. For more information, see <a href="http://msdn.microsoft.com/en-us/library/bb384936.aspx">Extension Methods (Visual Basic)</a> or <a href="http://msdn.microsoft.com/en-us/library/bb383977.aspx">Extension Methods (C# Programming Guide)</a>.

## See Also


#### Reference
<a href="T_GSF_Windows_Forms_FormExtensions">FormExtensions Class</a><br /><a href="Overload_GSF_Windows_Forms_FormExtensions_RestoreLocation">RestoreLocation Overload</a><br /><a href="N_GSF_Windows_Forms">GSF.Windows.Forms Namespace</a><br />