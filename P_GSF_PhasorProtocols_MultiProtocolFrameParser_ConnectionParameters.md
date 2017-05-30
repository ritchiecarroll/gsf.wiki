# MultiProtocolFrameParser.ConnectionParameters Property 
 

Gets or sets any connection specific <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> that may be applicable for the current <a href="P_GSF_PhasorProtocols_MultiProtocolFrameParser_PhasorProtocol">PhasorProtocol</a>.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> ConnectionParameters { get; set; }
```

**VB**<br />
``` VB
Public Property ConnectionParameters As <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a>
	Get
	Set
```

**C++**<br />
``` C++
public:
virtual property <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a>^ ConnectionParameters {
	<a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a>^ get () sealed;
	void set (<a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a>^ value) sealed;
}
```

**F#**<br />
``` F#
abstract ConnectionParameters : <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> with get, set
override ConnectionParameters : <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a> with get, set
```

**JavaScript**<br />
``` JavaScript
function get_ConnectionParameters();
function set_ConnectionParameters(value);
```


#### Property Value
Type: <a href="T_GSF_PhasorProtocols_IConnectionParameters">IConnectionParameters</a>

#### Implements
<a href="P_GSF_PhasorProtocols_IFrameParser_ConnectionParameters">IFrameParser.ConnectionParameters</a><br />

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_MultiProtocolFrameParser">MultiProtocolFrameParser Class</a><br /><a href="N_GSF_PhasorProtocols">GSF.PhasorProtocols Namespace</a><br />