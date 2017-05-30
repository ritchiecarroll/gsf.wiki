# VectorElement.TypeOfValue Property 
 

Gets or sets the physical type of the value or values contained by the element.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> TypeOfValue { get; set; }
```

**VB**<br />
``` VB
Public Overrides Property TypeOfValue As <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> TypeOfValue {
	<a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> get () override;
	void set (<a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> value) override;
}
```

**F#**<br />
``` F#
abstract TypeOfValue : <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> with get, set
override TypeOfValue : <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_TypeOfValue();
function set_TypeOfValue(value);
```


#### Property Value
Type: <a href="T_GSF_PQDIF_Physical_PhysicalType">PhysicalType</a>

## Remarks
This determines the data type and size of the value or values. The value of this property is only relevant when <a href="P_GSF_PQDIF_Physical_VectorElement_TypeOfElement">TypeOfElement</a> is either <a href="T_GSF_PQDIF_Physical_ElementType">Scalar</a> or <a href="T_GSF_PQDIF_Physical_ElementType">Vector</a>.

## See Also


#### Reference
<a href="T_GSF_PQDIF_Physical_VectorElement">VectorElement Class</a><br /><a href="N_GSF_PQDIF_Physical">GSF.PQDIF.Physical Namespace</a><br />