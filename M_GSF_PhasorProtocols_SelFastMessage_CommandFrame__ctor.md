# CommandFrame Constructor (DeviceCommand, MessagePeriod)
 

Creates a new <a href="T_GSF_PhasorProtocols_SelFastMessage_CommandFrame">CommandFrame</a> from specified parameters.

**Namespace:**&nbsp;<a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage</a><br />**Assembly:**&nbsp;GSF.PhasorProtocols (in GSF.PhasorProtocols.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public CommandFrame(
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command,
	<a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> messagePeriod
)
```

**VB**<br />
``` VB
Public Sub New ( 
	command As <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a>,
	messagePeriod As <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a>
)
```

**C++**<br />
``` C++
public:
CommandFrame(
	<a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> command, 
	<a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> messagePeriod
)
```

**F#**<br />
``` F#
new : 
        command : <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> * 
        messagePeriod : <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> -> CommandFrame
```

**JavaScript**<br />
``` JavaScript
GSF.PhasorProtocols.SelFastMessage.CommandFrame = function(command, messagePeriod);
```


#### Parameters
&nbsp;<dl><dt>command</dt><dd>Type: <a href="T_GSF_PhasorProtocols_DeviceCommand">GSF.PhasorProtocols.DeviceCommand</a><br />The <a href="T_GSF_PhasorProtocols_DeviceCommand">DeviceCommand</a> for this <a href="T_GSF_PhasorProtocols_SelFastMessage_CommandFrame">CommandFrame</a>.</dd><dt>messagePeriod</dt><dd>Type: <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">GSF.PhasorProtocols.SelFastMessage.MessagePeriod</a><br />The desired <a href="T_GSF_PhasorProtocols_SelFastMessage_MessagePeriod">MessagePeriod</a> for SEL device connection.</dd></dl>

## Remarks
This constructor is used by a consumer to generate an SEL Fast Message command frame.

## See Also


#### Reference
<a href="T_GSF_PhasorProtocols_SelFastMessage_CommandFrame">CommandFrame Class</a><br /><a href="Overload_GSF_PhasorProtocols_SelFastMessage_CommandFrame__ctor">CommandFrame Overload</a><br /><a href="N_GSF_PhasorProtocols_SelFastMessage">GSF.PhasorProtocols.SelFastMessage Namespace</a><br />