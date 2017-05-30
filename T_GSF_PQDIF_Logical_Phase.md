# Phase Enumeration
 

Phase types.

**Namespace:**&nbsp;<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical</a><br />**Assembly:**&nbsp;GSF.PQDIF (in GSF.PQDIF.dll) Version: 2.2.58-beta

## Syntax

**C#**<br />
``` C#
public enum Phase
```

**VB**<br />
``` VB
Public Enumeration Phase
```

**C++**<br />
``` C++
public enum class Phase
```

**F#**<br />
``` F#
type Phase
```

**JavaScript**<br />
``` JavaScript
GSF.PQDIF.Logical.Phase = function();
GSF.PQDIF.Logical.Phase.createEnum('GSF.PQDIF.Logical.Phase', false);
```


## Members
&nbsp;<table><tr><th></th><th>Member name</th><th>Value</th><th>Description</th></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.None">**None**</td><td>0</td><td>Phase is not applicable.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.AN">**AN**</td><td>1</td><td>A-to-neutral.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.BN">**BN**</td><td>2</td><td>B-to-neutral.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.CN">**CN**</td><td>3</td><td>C-to-neutral.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.NG">**NG**</td><td>4</td><td>Neutral-to-ground.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.AB">**AB**</td><td>5</td><td>A-to-B.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.BC">**BC**</td><td>6</td><td>B-to-C.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.CA">**CA**</td><td>7</td><td>C-to-A.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.Residual">**Residual**</td><td>8</td><td>Residual - the vector or point-on-wave sum of Phases A, B, and C. Should be zero in a perfectly balanced system.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.Net">**Net**</td><td>9</td><td>Net - the vector or point-on-wave sum of Phases A, B, C and the Neutral phase. Should be zero in a 4-wire system with no earth return path.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.PositiveSequence">**PositiveSequence**</td><td>10</td><td>Positive sequence.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.NegativeSequence">**NegativeSequence**</td><td>11</td><td>Negative sequence.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.ZeroSequence">**ZeroSequence**</td><td>12</td><td>Zero sequence.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.Total">**Total**</td><td>13</td><td>The value representing a total or other summarizing value in a multi-phase system.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.LineToNeutralAverage">**LineToNeutralAverage**</td><td>14</td><td>The value representing average of 3 line-neutral values.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.LineToLineAverage">**LineToLineAverage**</td><td>15</td><td>The value representing average of 3 line-line values.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.Worst">**Worst**</td><td>16</td><td>The value representing the "worst" of the 3 phases.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.Plus">**Plus**</td><td>17</td><td>DC Positive.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.Minus">**Minus**</td><td>18</td><td>DC Negative.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General1">**General1**</td><td>19</td><td>Generic Phase 1.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General2">**General2**</td><td>20</td><td>Generic Phase 2.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General3">**General3**</td><td>21</td><td>Generic Phase 3.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General4">**General4**</td><td>22</td><td>Generic Phase 4.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General5">**General5**</td><td>23</td><td>Generic Phase 5.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General6">**General6**</td><td>24</td><td>Generic Phase 6.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General7">**General7**</td><td>25</td><td>Generic Phase 7.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General8">**General8**</td><td>26</td><td>Generic Phase 8.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General9">**General9**</td><td>27</td><td>Generic Phase 9.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General10">**General10**</td><td>28</td><td>Generic Phase 10.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General11">**General11**</td><td>29</td><td>Generic Phase 11.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General12">**General12**</td><td>30</td><td>Generic Phase 12.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General13">**General13**</td><td>31</td><td>Generic Phase 13.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General14">**General14**</td><td>32</td><td>Generic Phase 14.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General15">**General15**</td><td>33</td><td>Generic Phase 15.</td></tr><tr><td /><td target="F:GSF.PQDIF.Logical.Phase.General16">**General16**</td><td>34</td><td>Generic Phase 16.</td></tr></table>

## See Also


#### Reference
<a href="N_GSF_PQDIF_Logical">GSF.PQDIF.Logical Namespace</a><br />