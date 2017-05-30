# QuantityCharacteristic Class
 

Specifies additional detail about the meaning of the series data.


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;GSF.PQDIF.Logical.QuantityCharacteristic<br />
**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static class QuantityCharacteristic
```

**VB**<br />
``` VB
Public NotInheritable Class QuantityCharacteristic
```

**C++**<br />
``` C++
public ref class QuantityCharacteristic abstract sealed
```

**F#**<br />
``` F#
[<AbstractClassAttribute>]
[<SealedAttribute>]
type QuantityCharacteristic =  class end
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.QuantityCharacteristic = function();

Type.createClass(
	'GSF.PQDIF.Logical.QuantityCharacteristic');
```

The QuantityCharacteristic type exposes the following members.


## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_QuantityCharacteristic_GetInfo">GetInfo</a></td><td>
Gets information about the quantity characteristic identified by the given ID.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_QuantityCharacteristic_ToName">ToName</a></td><td>
Returns the name of the given quantity characteristic.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")![Static member](media/static.gif "Static member")</td><td><a href="M_GSF_PQDIF_Logical_QuantityCharacteristic_ToString">ToString</a></td><td>
Returns a string representation of the given quantity characteristic.</td></tr></table>&nbsp;
<a href="#quantitycharacteristic-class">Back to Top</a>

## Fields
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_AngleFund">AngleFund</a></td><td>
Value of the power angle at fundamental frequency.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_ANSITDF">ANSITDF</a></td><td>
Transformer derating factor.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_ArithSum">ArithSum</a></td><td>
Arithmetic sum.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_AvgImbal">AvgImbal</a></td><td>
Imbalance by max deviation from average.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_CrestFactor">CrestFactor</a></td><td>
Crest factor.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DAxis">DAxis</a></td><td>
D axis components.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DAxisField">DAxisField</a></td><td>
D axis components.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DF">DF</a></td><td>
Displacement factor - Cosine of the phase angle between fundamental frequency voltage and current phasors.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DFArith">DFArith</a></td><td>
Displacement factor - IEEE arithmetic calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DFCoSDemand">DFCoSDemand</a></td><td>
Value of displacement power factor coincident with apparent power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DFDemand">DFDemand</a></td><td>
Value of displacement power factor for a demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_DFVector">DFVector</a></td><td>
Displacement factor - IEEE vector calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_EvenTHD">EvenTHD</a></td><td>
Even harmonic distortion (%).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_EvenTHDRMS">EvenTHDRMS</a></td><td>
Even THD normalized to RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrFreqMax">FlkrFreqMax</a></td><td>
Frequence of maximum flicker harmonic.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrMagAvg">FlkrMagAvg</a></td><td>
Flicker average RMS value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrMagMax">FlkrMagMax</a></td><td>
Magnitude of maximum flicker harmonic.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrMaxDVV">FlkrMaxDVV</a></td><td>
dV/V base.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPiLPF">FlkrPiLPF</a></td><td>
Pi LPF.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPiMax">FlkrPiMax</a></td><td>
Pi max.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPiRoot">FlkrPiRoot</a></td><td>
Pi root.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPiRootLPF">FlkrPiRootLPF</a></td><td>
Pi root LPF.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPLT">FlkrPLT</a></td><td>
Long term flicker.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPLTSlide">FlkrPLTSlide</a></td><td>
Sliding PLT.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrPST">FlkrPST</a></td><td>
Short term flicker.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrSpectrum">FlkrSpectrum</a></td><td>
Flicker spectrum VRMS(F).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FlkrWgtAvg">FlkrWgtAvg</a></td><td>
Spectrum weighted average.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_FormFactor">FormFactor</a></td><td>
Form factor.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Frequency">Frequency</a></td><td>
Frequency.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_HRMS">HRMS</a></td><td>
Harmonic RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_IHRMS">IHRMS</a></td><td>
Interharmonic RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Instantaneous">Instantaneous</a></td><td>
Instantaneous f(t).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_IT">IT</a></td><td>
IT.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_KFactor">KFactor</a></td><td>
Transformer K factor.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Linear">Linear</a></td><td>
Linear position.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_None">None</a></td><td>
No quantity characteristic.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_OddTHD">OddTHD</a></td><td>
Odd harmonic distortion (%).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_OddTHDRMS">OddTHDRMS</a></td><td>
Odd THD normalized to RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_P">P</a></td><td>
Real power (watts).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PCoQDemand">PCoQDemand</a></td><td>
Value of active power coincident with reactive power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PCoSDemand">PCoSDemand</a></td><td>
Value of active power coincident with apparent power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PDemand">PDemand</a></td><td>
Value of active power for a demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Peak">Peak</a></td><td>
Peak value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PF">PF</a></td><td>
True power factor - (Vrms * Irms) / P.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFArith">PFArith</a></td><td>
True power factor - IEEE arithmetic calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFCoPDemand">PFCoPDemand</a></td><td>
Value of true power factor coincident with active power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFCoQDemand">PFCoQDemand</a></td><td>
Value of true power factor coincident with reactive power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFCoSDemand">PFCoSDemand</a></td><td>
Value of true power factor coincident with apparent power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFDemand">PFDemand</a></td><td>
Value of true power factor for a demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFund">PFund</a></td><td>
Value of fundamental frequency real power.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PFVector">PFVector</a></td><td>
True power factor - IEEE vector calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PHarmonic">PHarmonic</a></td><td>
Net harmonic active power.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PHarmonicUnsigned">PHarmonicUnsigned</a></td><td>
Arithmetic sum harmonic active power.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIntg">PIntg</a></td><td>
Value of active power integrated over time (Energy - watt-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIntgNeg">PIntgNeg</a></td><td>
Value of active power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIntgNegFund">PIntgNegFund</a></td><td>
Value of active fundamental frequency power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIntgPos">PIntgPos</a></td><td>
Value of active power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIntgPosFund">PIntgPosFund</a></td><td>
Value of active fundamental frequency power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIVLIntg">PIVLIntg</a></td><td>
Value of active power integrated over time (Energy - watt-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIVLIntgNeg">PIVLIntgNeg</a></td><td>
Value of active power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIVLIntgNegFund">PIVLIntgNegFund</a></td><td>
Value of active fundamental frequency power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIVLIntgPos">PIVLIntgPos</a></td><td>
Value of active power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PIVLIntgPosFund">PIVLIntgPosFund</a></td><td>
Value of active fundamental frequency power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PPeakDemand">PPeakDemand</a></td><td>
Peak active power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_PPredDemand">PPredDemand</a></td><td>
Predicted value of active power for current demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Q">Q</a></td><td>
Reactive power (VAR).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QAxis">QAxis</a></td><td>
Q axis components.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QCoPDemand">QCoPDemand</a></td><td>
Value of reactive power coincident with active power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QCoSDemand">QCoSDemand</a></td><td>
Value of reactive power coincident with apparent power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QDemand">QDemand</a></td><td>
Value of reactive power for a demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QFund">QFund</a></td><td>
Value of the reactive power at fundamental frequency.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIntg">QIntg</a></td><td>
Value of reactive power integrated over time (var-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIntgNeg">QIntgNeg</a></td><td>
Value of reactive power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIntgNegFund">QIntgNegFund</a></td><td>
Value of fundamental frequency reactive power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIntgPos">QIntgPos</a></td><td>
Value of reactive power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIntgPosFund">QIntgPosFund</a></td><td>
Value of fundamental frequency reactive power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIVLIntg">QIVLIntg</a></td><td>
Value of reactive power integrated over time (var-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIVLIntgNeg">QIVLIntgNeg</a></td><td>
Value of reactive power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIVLIntgNegFund">QIVLIntgNegFund</a></td><td>
Value of fundamental frequency reactive power integrated over time (Energy - watt-hours) in the negative direction (away from load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIVLIntgPos">QIVLIntgPos</a></td><td>
Value of reactive power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QIVLIntgPosFund">QIVLIntgPosFund</a></td><td>
Value of fundamental frequency reactive power integrated over time (Energy - watt-hours) in the positive direction (toward load).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QPeakDemand">QPeakDemand</a></td><td>
Peak reactive power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_QPredDemand">QPredDemand</a></td><td>
Predicted value of reactive power for current demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_RMS">RMS</a></td><td>
RMS value.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_RMSDemand">RMSDemand</a></td><td>
RMS value of current for a demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_RMSPeakDemand">RMSPeakDemand</a></td><td>
Peak demand current.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Rotational">Rotational</a></td><td>
Rotational position.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_S">S</a></td><td>
Apparent power (VA).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_S0S1">S0S1</a></td><td>
Zero sequence component unbalance (%).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_S2S1">S2S1</a></td><td>
Negative sequence component unbalance (%).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SArith">SArith</a></td><td>
Value of apparent power - IEEE arithmetic calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SArithFund">SArithFund</a></td><td>
Value of fundamental frequency apparent power - IEEE arithmetic calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SCoPDemand">SCoPDemand</a></td><td>
Apparent power coincident with active power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SCoQDemand">SCoQDemand</a></td><td>
Apparent power coincident with reactive power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SDemand">SDemand</a></td><td>
Value of apparent power for a demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SFund">SFund</a></td><td>
Value of fundamental frequency apparent power.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SIntg">SIntg</a></td><td>
Value of apparent power integrated over time (VA-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SIntgFund">SIntgFund</a></td><td>
Value of fundamental frequency apparent power integrated over time (VA-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SIVLIntg">SIVLIntg</a></td><td>
Value of apparent power integrated over time (VA-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SIVLIntgFund">SIVLIntgFund</a></td><td>
Value of fundamental frequency apparent power integrated over time (VA-hours).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SNeg">SNeg</a></td><td>
Negative sequence component.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SPeakDemand">SPeakDemand</a></td><td>
Peak apparent power demand.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Spectra">Spectra</a></td><td>
Spectra F(F).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SpectraHGroup">SpectraHGroup</a></td><td>
Spectra by harmonic group index.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SpectraIGroup">SpectraIGroup</a></td><td>
Spectra by interharmonic group index.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SPos">SPos</a></td><td>
Positive sequence component.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SPredDemand">SPredDemand</a></td><td>
Predicted value of apparent power for current demand interval.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_Status">Status</a></td><td>
Status data.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SVector">SVector</a></td><td>
Value of apparent power - IEEE vector calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SVectorFund">SVectorFund</a></td><td>
Value of fundamental frequency apparent power - IEEE vector calculations.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_SZero">SZero</a></td><td>
Zero sequence component.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TDD">TDD</a></td><td>
Total demand distortion.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TID">TID</a></td><td>
Total interharmonic distortion.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TIDRMS">TIDRMS</a></td><td>
Total interharmonic distortion normalized to RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TIF">TIF</a></td><td>
TIF.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TIFRMS">TIFRMS</a></td><td>
TIF normalized to RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TotalTHD">TotalTHD</a></td><td>
Total harmonic distortion (%).</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TotalTHDRMS">TotalTHDRMS</a></td><td>
Total THD normalized to RMS.</td></tr><tr><td>![Public field](media/pubfield.gif "Public field")![Static member](media/static.gif "Static member")</td><td><a href="F_GSF_PQDIF_Logical_QuantityCharacteristic_TransferFunc">TransferFunc</a></td><td>
Transfer function.</td></tr></table>&nbsp;
<a href="#quantitycharacteristic-class">Back to Top</a>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />