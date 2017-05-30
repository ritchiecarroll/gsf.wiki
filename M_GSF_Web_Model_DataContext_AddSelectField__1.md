# DataContext.AddSelectField(*TOption*) Method (String, Boolean, String, String, String, String, String, String, String, String, String, String, String, String, Boolean, RecordRestriction, Boolean, String, Boolean, String, Boolean, String, String)
 

Generates template based select field based on specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_Web_Model">GSF.Web.Model</a><br />**Assembly:**&nbsp;GSF.Web (in GSF.Web.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> AddSelectField<TOption>(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldName,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> required,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> optionValueFieldName,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> optionLabelFieldName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> optionSortFieldName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldLabel = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> fieldID = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> groupDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> labelDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> requiredDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> customDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> dependencyFieldName = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> optionDataBinding = null,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> toolTip = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialFocus = false,
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> restriction = null,
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowUnset = false,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> unsetCaption = "Select value...",
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> addEmptyRow = false,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> emptyRowValue = "",
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> showNoRecordOption = false,
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> noRecordValue = "-1",
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> noRecordText = "No records"
)
where TOption : class, new()

```

**VB**<br />
``` VB
Public Function AddSelectField(Of TOption As {Class, New}) ( 
	fieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	required As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a>,
	optionValueFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>,
	Optional optionLabelFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional optionSortFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional fieldLabel As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional fieldID As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional groupDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional labelDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional requiredDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional customDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional dependencyFieldName As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional optionDataBinding As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional toolTip As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = Nothing,
	Optional initialFocus As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional restriction As <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> = Nothing,
	Optional allowUnset As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional unsetCaption As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "Select value...",
	Optional addEmptyRow As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional emptyRowValue As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "",
	Optional showNoRecordOption As <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">Boolean</a> = false,
	Optional noRecordValue As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "-1",
	Optional noRecordText As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a> = "No records"
) As <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>
```

**C++**<br />
``` C++
public:
generic<typename TOption>
where TOption : ref class, gcnew()
<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ AddSelectField(
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldName, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> required, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ optionValueFieldName, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ optionLabelFieldName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ optionSortFieldName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldLabel = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ fieldID = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ groupDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ labelDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ requiredDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ customDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ dependencyFieldName = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ optionDataBinding = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ toolTip = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> initialFocus = false, 
	<a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a>^ restriction = nullptr, 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> allowUnset = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ unsetCaption = L"Select value...", 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> addEmptyRow = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ emptyRowValue = L"", 
	<a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> showNoRecordOption = false, 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ noRecordValue = L"-1", 
	<a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a>^ noRecordText = L"No records"
)
```

**F#**<br />
``` F#
member AddSelectField : 
        fieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        required : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        optionValueFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?optionLabelFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?optionSortFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?fieldLabel : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?fieldID : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?groupDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?labelDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?requiredDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?customDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?dependencyFieldName : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?optionDataBinding : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?toolTip : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?initialFocus : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?restriction : <a href="T_GSF_Data_Model_RecordRestriction">RecordRestriction</a> * 
        ?allowUnset : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?unsetCaption : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?addEmptyRow : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?emptyRowValue : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?showNoRecordOption : <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">bool</a> * 
        ?noRecordValue : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> * 
        ?noRecordText : <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a> 
(* Defaults:
        let _optionLabelFieldName = defaultArg optionLabelFieldName null
        let _optionSortFieldName = defaultArg optionSortFieldName null
        let _fieldLabel = defaultArg fieldLabel null
        let _fieldID = defaultArg fieldID null
        let _groupDataBinding = defaultArg groupDataBinding null
        let _labelDataBinding = defaultArg labelDataBinding null
        let _requiredDataBinding = defaultArg requiredDataBinding null
        let _customDataBinding = defaultArg customDataBinding null
        let _dependencyFieldName = defaultArg dependencyFieldName null
        let _optionDataBinding = defaultArg optionDataBinding null
        let _toolTip = defaultArg toolTip null
        let _initialFocus = defaultArg initialFocus false
        let _restriction = defaultArg restriction null
        let _allowUnset = defaultArg allowUnset false
        let _unsetCaption = defaultArg unsetCaption "Select value..."
        let _addEmptyRow = defaultArg addEmptyRow false
        let _emptyRowValue = defaultArg emptyRowValue ""
        let _showNoRecordOption = defaultArg showNoRecordOption false
        let _noRecordValue = defaultArg noRecordValue "-1"
        let _noRecordText = defaultArg noRecordText "No records"
*)
-> <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">string</a>  when 'TOption : not struct, new()

```

**JavaScript**<br />
``` JavaScript

```


#### Parameters
&nbsp;<dl><dt>fieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name for value of select field.</dd><dt>required</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Determines if field name is required.</dd><dt>optionValueFieldName</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name for ID of option data.</dd><dt>optionLabelFieldName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name for label of option data, defaults to *optionValueFieldName*</dd><dt>optionSortFieldName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Field name for sort order of option data, defaults to *optionLabelFieldName*</dd><dt>fieldLabel (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Label name for select field, defaults to *fieldName*.</dd><dt>fieldID (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />ID to use for select field; defaults to select + *fieldName*.</dd><dt>groupDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Data-bind operations to apply to outer form-group div, if any.</dd><dt>labelDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Data-bind operations to apply to label, if any.</dd><dt>requiredDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Boolean data-bind operation to apply to required state, if any.</dd><dt>customDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Extra custom data-binding operations to apply to field, if any.</dd><dt>dependencyFieldName (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Defines default "enabled" subordinate data-bindings based a single boolean field, e.g., a check-box.</dd><dt>optionDataBinding (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Data-bind operations to apply to each option value, if any.</dd><dt>toolTip (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Tool tip text to apply to field, if any.</dd><dt>initialFocus (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Use field for initial focus.</dd><dt>restriction (Optional)</dt><dd>Type: <a href="T_GSF_Data_Model_RecordRestriction">GSF.Data.Model.RecordRestriction</a><br />Record restriction to apply, if any.</dd><dt>allowUnset (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if select can have no selected value.</dd><dt>unsetCaption (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Label to show when no value is selected; defaults to "Select value...".</dd><dt>addEmptyRow (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if an empty row should be added to options list.</dd><dt>emptyRowValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Value to use for empty row; defaults to empty string.</dd><dt>showNoRecordOption (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/a28wyd50" target="_blank">System.Boolean</a><br />Flag that determines if an option representing no records should be shown if select query returns no values.</dd><dt>noRecordValue (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Value for no records option when select query returns no values; defaults to "-1".</dd><dt>noRecordText (Optional)</dt><dd>Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">System.String</a><br />Text for no records option when select query returns no values; defaults to "No records".</dd></dl>

#### Type Parameters
&nbsp;<dl><dt>TOption</dt><dd>Modeled table for option data.</dd></dl>

#### Return Value
Type: <a href="http://msdn2.microsoft.com/en-us/library/s1wwdcbf" target="_blank">String</a><br />Generated HTML for new text field based on specified parameters.

## See Also


#### Reference
<a href="T_GSF_Web_Model_DataContext">DataContext Class</a><br /><a href="Overload_GSF_Web_Model_DataContext_AddSelectField">AddSelectField Overload</a><br /><a href="N_GSF_Web_Model">GSF.Web.Model Namespace</a><br />