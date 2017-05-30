# CompletenessReportingProcess.SetArguments Method 
 

Applies any received command line arguments for the reporting process.

**Namespace:**&nbsp;<a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports</a><br />**Assembly:**&nbsp;GSF.TimeSeries (in GSF.TimeSeries.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public override void SetArguments(
	<a href="T_GSF_Console_Arguments">Arguments</a> args
)
```

**VB**<br />
``` VB
Public Overrides Sub SetArguments ( 
	args As <a href="T_GSF_Console_Arguments">Arguments</a>
)
```

**C++**<br />
``` C++
public:
virtual void SetArguments(
	<a href="T_GSF_Console_Arguments">Arguments</a>^ args
) override
```

**F#**<br />
``` F#
abstract SetArguments : 
        args : <a href="T_GSF_Console_Arguments">Arguments</a> -> unit 
override SetArguments : 
        args : <a href="T_GSF_Console_Arguments">Arguments</a> -> unit 
```

**JavaScript**<br />
``` JavaScript
function SetArguments(args);
```


#### Parameters
&nbsp;<dl><dt>args</dt><dd>Type: <a href="T_GSF_Console_Arguments">GSF.Console.Arguments</a><br />Received command line arguments.</dd></dl>

#### Implements
<a href="M_GSF_TimeSeries_Reports_IReportingProcess_SetArguments">IReportingProcess.SetArguments(Arguments)</a><br />

## See Also


#### Reference
<a href="T_GSF_TimeSeries_Reports_CompletenessReportingProcess">CompletenessReportingProcess Class</a><br /><a href="N_GSF_TimeSeries_Reports">GSF.TimeSeries.Reports Namespace</a><br />