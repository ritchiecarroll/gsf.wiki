# QuantityUnits Enumeration
 

Units of data defined in a PQDIF file.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum QuantityUnits
```

**VB**<br />
``` VB
Public Enumeration QuantityUnits
```

**C++**<br />
``` C++
public enum class QuantityUnits
```

**F#**<br />
``` F#
type QuantityUnits
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.QuantityUnits = function();
GSF.PQDIF.Logical.QuantityUnits.createEnum('GSF.PQDIF.Logical.QuantityUnits', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.None">**None**</td><td>0</td><td>Unitless.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Timestamp">**Timestamp**</td><td>1</td><td>Absolute time. Each timestamp in the series must be in absolute time using the <a href="T_GSF_PQDIF_Physical_PhysicalType">Timestamp</a> type.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Seconds">**Seconds**</td><td>2</td><td>Seconds relative to the start time of an observation.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Cycles">**Cycles**</td><td>3</td><td>Cycles relative to the start time of an observation.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Volts">**Volts**</td><td>6</td><td>Volts.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Amps">**Amps**</td><td>7</td><td>Amperes.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.VoltAmps">**VoltAmps**</td><td>8</td><td>Volt-amperes.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Watts">**Watts**</td><td>9</td><td>Watts.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Vars">**Vars**</td><td>10</td><td>Volt-amperes reactive.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Ohms">**Ohms**</td><td>11</td><td>Ohms.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Siemens">**Siemens**</td><td>12</td><td>Siemens.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.VoltsPerAmp">**VoltsPerAmp**</td><td>13</td><td>Volts per ampere.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Joules">**Joules**</td><td>14</td><td>Joules.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Hertz">**Hertz**</td><td>15</td><td>Hertz.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Celcius">**Celcius**</td><td>16</td><td>Celcius.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Degrees">**Degrees**</td><td>17</td><td>Degrees of arc.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Decibels">**Decibels**</td><td>18</td><td>Decibels.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Percent">**Percent**</td><td>19</td><td>Percent.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.PerUnit">**PerUnit**</td><td>20</td><td>Per-unit.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Samples">**Samples**</td><td>21</td><td>Number of counts or samples.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.VarHours">**VarHours**</td><td>22</td><td>Energy in var-hours.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.WattHours">**WattHours**</td><td>23</td><td>Energy in watt-hours.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.VoltAmpHours">**VoltAmpHours**</td><td>24</td><td>Energy in VA-hours.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.MetersPerSecond">**MetersPerSecond**</td><td>25</td><td>Meters/second.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.MilesPerHour">**MilesPerHour**</td><td>26</td><td>Miles/hour.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Bars">**Bars**</td><td>27</td><td>Pressure in bars.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Pascals">**Pascals**</td><td>28</td><td>Pressure in pascals.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Newtons">**Newtons**</td><td>29</td><td>Force in newtons.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.NewtonMeters">**NewtonMeters**</td><td>30</td><td>Torque in newton-meters.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.RevolutionsPerMinute">**RevolutionsPerMinute**</td><td>31</td><td>Revolutions/minute.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.RadiansPerSecond">**RadiansPerSecond**</td><td>32</td><td>Radians/second.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Meters">**Meters**</td><td>33</td><td>Meters.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.WeberTurns">**WeberTurns**</td><td>34</td><td>Flux linkage in Weber Turns.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Teslas">**Teslas**</td><td>35</td><td>Flux density in teslas.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.Webers">**Webers**</td><td>36</td><td>Magnetic field in webers.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.VoltsPerVolt">**VoltsPerVolt**</td><td>37</td><td>Volts/volt transfer function.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.AmpsPerAmp">**AmpsPerAmp**</td><td>38</td><td>Amps/amp transfer function.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.QuantityUnits.AmpsPerVolt">**AmpsPerVolt**</td><td>39</td><td>Impedance transfer function.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />