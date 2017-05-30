# ErrorModule.Logger Property 
 

Gets the <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> object used by the <a href="T_GSF_ErrorManagement_ErrorModule">ErrorModule</a> object for logging exceptions.

**Namespace:**&nbsp;<a href="N_GSF_ErrorManagement">GSF.ErrorManagement</a><br />**Assembly:**&nbsp;GSF.Core (in GSF.Core.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public static <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> Logger { get; }
```

**VB**<br />
``` VB
Public Shared ReadOnly Property Logger As <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>
	Get
```

**C++**<br />
``` C++
public:
static property <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>^ Logger {
	<a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>^ get ();
}
```

**F#**<br />
``` F#
static member Logger : <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a> with get

```

**JavaScript**<br />
``` JavaScript
GSF.ErrorManagement.ErrorModule.get_Logger = function();

```


#### Property Value
Type: <a href="T_GSF_ErrorManagement_ErrorLogger">ErrorLogger</a>

## Remarks
Logger property can be used for logging handled exception throughout the web application.

## Examples
This example shows the use of Logger for logging handled exception: 
```
using System;
using GSF.ErrorManagement;

namespace WebApp
{
    public partial class _Default : System.Web.UI.Page
    {
        protected void Page_Load(object sender, EventArgs e)
        {
            try
            {
                string s = null;
                s.ToCharArray();            // This will result in NullReferenceException.
            }
            catch (Exception ex)
            {
                ErrorModule.Logger.Log(ex); // Log the encountered exception.
            }
        }
    }
}
```


## See Also


#### Reference
<a href="T_GSF_ErrorManagement_ErrorModule">ErrorModule Class</a><br /><a href="N_GSF_ErrorManagement">GSF.ErrorManagement Namespace</a><br />