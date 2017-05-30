# DataContext.AddInputField Method (String, Boolean, Int32, String, String, String, String, String, String, String, String, String, Boolean, Boolean)
 

Generates template based input text field based on specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> AddInputField(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> required,
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxLength = 0,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> inputType = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldLabel = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldID = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> groupDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> labelDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> requiredDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> customDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> dependencyFieldName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> toolTip = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialFocus = false,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> enableHotLinks = true
)
```

**VB**<br />
``` VB
Public Function AddInputField ( 
	fieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	required As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	Optional maxLength As <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">Integer</a> = 0,
	Optional inputType As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional fieldLabel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional fieldID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional groupDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional labelDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional requiredDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional customDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional dependencyFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional toolTip As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional initialFocus As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional enableHotLinks As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = true
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ AddInputField(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> required, 
	<a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> maxLength = 0, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ inputType = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldLabel = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldID = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ groupDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ labelDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ requiredDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ customDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ dependencyFieldName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ toolTip = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialFocus = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> enableHotLinks = true
)
```

**F#**<br />
``` F#
member AddInputField : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        required : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?maxLength : <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">int</a> * 
        ?inputType : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?fieldLabel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?fieldID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?groupDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?labelDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?requiredDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?customDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dependencyFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?toolTip : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?initialFocus : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?enableHotLinks : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> 
(* Defaults:
        let _maxLength = defaultArg maxLength 0
        let _inputType = defaultArg inputType null
        let _fieldLabel = defaultArg fieldLabel null
        let _fieldID = defaultArg fieldID null
        let _groupDataBinding = defaultArg groupDataBinding null
        let _labelDataBinding = defaultArg labelDataBinding null
        let _requiredDataBinding = defaultArg requiredDataBinding null
        let _customDataBinding = defaultArg customDataBinding null
        let _dependencyFieldName = defaultArg dependencyFieldName null
        let _toolTip = defaultArg toolTip null
        let _initialFocus = defaultArg initialFocus false
        let _enableHotLinks = defaultArg enableHotLinks true
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 

```

**JavaScript**<br />
``` JavaScript
function AddInputField(fieldName, required, maxLength, inputType, fieldLabel, fieldID, groupDataBinding, labelDataBinding, requiredDataBinding, customDataBinding, dependencyFieldName, toolTip, initialFocus, enableHotLinks);
```


#### Parameters
&nbsp;<dl><dt>fieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name for input text field.</dd><dt>required</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if field name is required.</dd><dt>maxLength (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/td2s409d" target="_blank">System.Int32</a><br />Defines maximum input field length.</dd><dt>inputType (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Input field type, defaults to text.</dd><dt>fieldLabel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Label name for input text field, defaults to *fieldName*.</dd><dt>fieldID (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />ID to use for input field; defaults to input + *fieldName*.</dd><dt>groupDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Data-bind operations to apply to outer form-group div, if any.</dd><dt>labelDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Data-bind operations to apply to label, if any.</dd><dt>requiredDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Boolean data-bind operation to apply to required state, if any.</dd><dt>customDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Extra custom data-binding operations to apply to field, if any.</dd><dt>dependencyFieldName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines default "enabled" subordinate data-bindings based a single boolean field, e.g., a check-box.</dd><dt>toolTip (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Tool tip text to apply to field, if any.</dd><dt>initialFocus (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Use field for initial focus.</dd><dt>enableHotLinks (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Enable clickable URLs and e-mail addresses in view mode.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Generated HTML for new input field based on specified parameters.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_AddInputField">AddInputField Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />