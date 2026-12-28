## Every change, next to its patent

The Zemax files are stored as UTF-16, so GitHub can't show what changed in them. This lists all of it: 217 lines in nine Zemax files and seven lines in `lens_properties_list.txt`. The patent excerpts are marked in yellow where they print the value.

| Kind of change in the Zemax files | Lines |
| --- | ---: |
| Printed in the patent | 46 |
| Worked out from the patent | 3 |
| Follows from another change | 9 |
| Leftover removed | 1 |
| Ray tracing setting | 1 |
| Automatic semi-diameter | 153 |
| Number format only | 4 |

Zemax recalculates automatic semi-diameters itself. They are updated with traced rays, so that they fit the corrected lenses. The 4 "number format only" lines hold the same number, written differently.

Please look hardest at 10281683, the weakest case.

## 895045

Rudolph 1908, camera lens. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/0895045), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/895045.pdf), commit 4c51f09ec204f42292762bfc4016ab5deda32261

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| 895045a<br>**Surface 6, thickness of the last lens** | 2.8 | **1.8** | **Printed in the patent.** Example 1 prints d₄ = 1.8. <br><sub>Page 1, right column, lines 73 to 78</sub> |
| 895045a<br>**Surface 7, distance to the image** | 92.421 | **98.283** | **Not in the patent.** Follows from the change above: the image plane sits at the paraxial focus, as before, and the focus moved. |
| 895045b<br>**Surface 2, index of the second lens** | 1.5939 | **1.5639** | **Printed in the patent.** Example 2 prints n<sub>D</sub> = 1.5639 for lens L₂. Two digits were mixed up. <br><sub>Page 1, right column, lines 94 to 97</sub> |
| 895045b<br>**Surface 1, partial dispersion of the first glass** | 25.45 | **0** | **Leftover removed.** The patent prints no partial dispersion, and 25.45 is no possible value for one. It equals the Abbe number of the first glass in 895045a, so it looks like a leftover from copying that file. The other glasses have 0. <br><sub>Page 1, right column, lines 94 to 97</sub> |
| 895045b<br>**Surface 7, distance to the image** | 72.749 | **93.524** | **Not in the patent.** Follows from the change above: the image plane sits at the paraxial focus, as before, and the focus moved. |

*Example 1: d₄ = 1.8*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/895045a.png" alt="Example 1: d₄ = 1.8" width="560">

*Example 2: n<sub>D</sub> of L₂ = 1.5639*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/895045b.png" alt="Example 2: index of L₂ = 1.5639" width="558">

*Lines 56 to 62: both examples have focal length 100*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/895045-f.png" alt="Lines 56 to 62: both examples have focal length 100" width="508">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| Focal length of 895045a | 93.2 | **101.1** | 100 |
| Focal length of 895045b | 79.4 | **100.0** | 100 |

<details>
<summary>All 21 changed lines in 895045a.zmx and 895045b.zmx</summary>

```diff
@@ 895045a.zmx, surface 1 @@
- DIAM 5.842431871783 0 0 0 1 ""
+ DIAM 6.101944758351E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 2 @@
- DIAM 4.099654905591 0 0 0 1 ""
+ DIAM 4.283307716198E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 3 @@
- DIAM 4.074010319942 0 0 0 1 ""
+ DIAM 4.321595185981E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 4 @@
- DIAM 3.389002577188 0 0 0 1 ""
+ DIAM 3.675189564186E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 5 @@
- DIAM 3.984759114843 0 0 0 1 ""
+ DIAM 4.220225104940E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 6 @@
- DISZ 2.8
- DIAM 5.378807907459 0 0 0 1 ""
+ DISZ 1.8
+ DIAM 5.756725303163E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 7 @@
- DISZ 9.242214647753E+1
- DIAM 5.756786181881 0 0 0 1 ""
+ DISZ 9.828319721371E+001
+ DIAM 5.627819891131E+000 0 0 0 1 ""
@@ 895045a.zmx, surface 8 @@
- DIAM 5.248543672451E+1 0 0 0 1 ""
+ DIAM 5.773907923881E+001 0 0 0 1 ""
@@ 895045b.zmx, surface 1 @@
- GLAS ___BLANK 1 0 1.6042 3.356E+1 2.545E+1 0 0 0 0 0
- DIAM 5.533091662779 0 0 0 1 ""
+ GLAS ___BLANK 1 0 1.6042 3.356E+1 0 0 0 0 0 0
+ DIAM 6.196291752617E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 2 @@
- GLAS ___BLANK 1 0 1.5939 4.049E+1 0 0 0 0 0 0
- DIAM 3.969144135753 0 0 0 1 ""
+ GLAS ___BLANK 1 0 1.5639 4.049E+1 0 0 0 0 0 0
+ DIAM 4.474421345594E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 3 @@
- DIAM 3.540501548051 0 0 0 1 ""
+ DIAM 4.178112398259E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 4 @@
- DIAM 2.820891337169 0 0 0 1 ""
+ DIAM 3.580440496194E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 5 @@
- DIAM 3.586815144257 0 0 0 1 ""
+ DIAM 4.219699337962E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 6 @@
- DIAM 4.729820711015 0 0 0 1 ""
+ DIAM 5.521615019769E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 7 @@
- DISZ 7.274854156811E+1
- DIAM 5.069539332768 0 0 0 1 ""
+ DISZ 9.352433473402E+001
+ DIAM 5.703348104848E+000 0 0 0 1 ""
@@ 895045b.zmx, surface 8 @@
- DIAM 4.830908235776E+1 0 0 0 1 ""
+ DIAM 5.795719284560E+001 0 0 0 1 ""
```

</details>

## 2031792

Richter 1936, wide-angle camera lens. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/2031792), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/2031792.pdf), commit 171672783868a2c452fc615027ee8078d15b23d4

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| 2031792a<br>**Surfaces 4 and 5, the two halves of the central air gap** | 6.99 + 6.99 = 13.98 | **6.49 + 6.49 = 12.98** | **Printed in the patent.** The first example prints l₂ = 12.98. The file splits the gap in two at the stop. <br><sub>Page 2, left column, table at lines 8 to 20; also Fig. 1</sub> |
| 2031792a<br>**Surface 9, distance to the image** | 51.503 | **51.942** | **Not in the patent.** Follows from the change above: the image plane sits at the paraxial focus, as before, and the focus moved. |
| 2031792b<br>**Surface 8, radius r₇** | −17.70 | **−18.95** | **Printed in the patent.** The second example prints r₇ = 18.95. The file copied r₂ with a pickup, which makes the lens symmetrical, but the patent says the outer lenses are dissymmetrical. The pickup is removed. <br><sub>Page 2, left column, lines 21 to 42; also Fig. 2</sub> |
| 2031792b<br>**Surface 9, radius r₈** | −12.63 | **−12.93** | **Printed in the patent.** The second example prints r₈ = 12.93. Same cause: a pickup of r₁, now removed. <br><sub>Page 2, left column, lines 21 to 42; also Fig. 2</sub> |
| 2031792b<br>**Surface 9, distance to the image** | 63.234 | **60.455** | **Not in the patent.** Follows from the change above: the image plane sits at the paraxial focus, as before, and the focus moved. |

*First example: l₂ = 12.98*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/2031792a.png" alt="First example: l₂ = 12.98" width="478">

*Second example: r₇ = 18.95, r₈ = 12.93 and focal length 75.7*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/2031792b.png" alt="Second example: r₇ = 18.95, r₈ = 12.93 and focal length 75.7" width="512">

*Page 1, right column: focal length 66.0 for the first example*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/2031792-f.png" alt="Page 1, right column: focal length 66.0 for the first example" width="486">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| Focal length of 2031792a | 66.48 | **66.04** | 66.0 |
| Focal length of 2031792b | 78.93 | **75.95** | 75.7 |

<details>
<summary>All 26 changed lines in 2031792a.zmx and 2031792b.zmx</summary>

```diff
@@ 2031792a.zmx, surface 1 @@
- DIAM 1.061505860254E+1 0 0 0 1 ""
+ DIAM 1.039074006904E+001 0 0 0 1 ""
@@ 2031792a.zmx, surface 2 @@
- DIAM 1.010164604216E+1 0 0 0 1 ""
+ DIAM 9.604155429328E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 3 @@
- DIAM 7.787506758672 0 0 0 1 ""
+ DIAM 7.510669832936E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 4 @@
- DISZ 6.99
- DIAM 6.739570692914 0 0 0 1 ""
+ DISZ 6.49
+ DIAM 6.536182042348E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 5 @@
- DISZ 6.99
- DIAM 1.997300547187 0 0 0 1 ""
+ DISZ 6.49
+ DIAM 1.997473377138E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 6 @@
- DIAM 6.689632990403 0 0 0 1 ""
+ DIAM 6.491476544926E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 7 @@
- DIAM 7.710860756614 0 0 0 1 ""
+ DIAM 7.445212510789E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 8 @@
- DIAM 9.917267622839 0 0 0 1 ""
+ DIAM 9.455939025700E+000 0 0 0 1 ""
@@ 2031792a.zmx, surface 9 @@
- DISZ 5.150266793415E+1
- DIAM 1.053219020618E+1 0 0 0 1 ""
+ DISZ 5.194152138080E+001
+ DIAM 1.031509991761E+001 0 0 0 1 ""
@@ 2031792a.zmx, surface 10 @@
- DIAM 6.831008039794E+1 0 0 0 1 ""
+ DIAM 6.746440271602E+001 0 0 0 1 ""
@@ 2031792b.zmx, surface 1 @@
- DIAM 1.171246006521E+1 0 0 0 1 ""
+ DIAM 1.168895770494E+001 0 0 0 1 ""
@@ 2031792b.zmx, surface 2 @@
- DIAM 1.079841042434E+1 0 0 0 1 ""
+ DIAM 1.075018990272E+001 0 0 0 1 ""
@@ 2031792b.zmx, surface 3 @@
- DIAM 8.516717973119 0 0 0 1 ""
+ DIAM 8.489122710971E+000 0 0 0 1 ""
@@ 2031792b.zmx, surface 4 @@
- DIAM 7.498507747275 0 0 0 1 ""
+ DIAM 7.477709394300E+000 0 0 0 1 ""
@@ 2031792b.zmx, surface 5 @@
- DIAM 2.412509115995 0 0 0 1 ""
+ DIAM 2.321809383754E+000 0 0 0 1 ""
@@ 2031792b.zmx, surface 6 @@
- DIAM 7.452851877214 0 0 0 1 ""
+ DIAM 7.432651757865E+000 0 0 0 1 ""
@@ 2031792b.zmx, surface 7 @@
- DIAM 8.450343652196 0 0 0 1 ""
+ DIAM 8.423987934459E+000 0 0 0 1 ""
@@ 2031792b.zmx, surface 8 @@
- CURV -5.649717514124293800E-002 4 2 -1. 0 ""
- DIAM 1.064789893216E+1 0 0 0 1 ""
+ CURV -5.277044854881E-002 0 0 0 0 ""
+ DIAM 1.084535131614E+001 0 0 0 1 ""
@@ 2031792b.zmx, surface 9 @@
- CURV -7.917656373713380400E-002 4 1 -1. 0 ""
- DISZ 6.323399682759E+1
- DIAM 1.169122616234E+1 0 0 0 1 ""
+ CURV -7.733952049497E-002 0 0 0 0 ""
+ DISZ 6.045531337196E+001
+ DIAM 1.183299670240E+001 0 0 0 1 ""
@@ 2031792b.zmx, surface 10 @@
- DIAM 7.982494925525E+1 0 0 0 1 ""
+ DIAM 7.604542703828E+001 0 0 0 1 ""
```

</details>

## 6016226

Arisawa 2000, microscope objective. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6016226), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/6016226.pdf), commit dba5d2f17377d67780b9ffe62e9fc5290902fd13

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| **Surface 17, index of lens L12** | 1.465 | **1.456** | **Printed in the patent.** Table 1 prints n12 = 1.456. Two digits were swapped. <br><sub>Column 5, Table 1 continued, row r17</sub> |
| **Entrance pupil diameter** | 1.35 | **1.2467** | **Worked out from the patent.** The patent gives an NA of 0.62. 1.2467 is 2 × 0.62 × the focal length of 1.0054. The old value gave 0.67. <br><sub>Column 4, last paragraph before Table 1</sub> |
| **Surface 29, distance to the image** | 14.524 | **14.808** | **Not in the patent.** Follows from the index: this is the new paraxial focus. It is also the working distance, which the patent gives as 14.81. <br><sub>Column 4, last paragraph before Table 1</sub> |

*Table 1: n12 = 1.456*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/6016226-t.png" alt="Table 1: n12 = 1.456" width="485">

*Working distance 14.81 mm and NA 0.62*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/6016226-wd.png" alt="Working distance 14.81 mm and NA 0.62" width="442">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| Working distance | 14.52 | **14.81** | 14.81 |
| NA | 0.67 | **0.62** | 0.62 |

<details>
<summary>All 33 changed lines in 6016226.zmx</summary>

```diff
@@ 6016226.zmx, header @@
- ENPD 1.35
+ ENPD 1.2467
@@ 6016226.zmx, surface 1 @@
- DIAM 8.277348178504E-1 0 0 0 1 ""
+ DIAM 7.755249035009E-001 0 0 0 1 ""
@@ 6016226.zmx, surface 2 @@
- DIAM 9.856642241391E-1 0 0 0 1 ""
+ DIAM 9.202699925059E-001 0 0 0 1 ""
@@ 6016226.zmx, surface 3 @@
- DIAM 1.04480127064 0 0 0 1 ""
+ DIAM 9.716061253493E-001 0 0 0 1 ""
@@ 6016226.zmx, surface 4 @@
- DIAM 1.893331628852 0 0 0 1 ""
+ DIAM 1.755148939919E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 5 @@
- DIAM 2.500503392257 0 0 0 1 ""
+ DIAM 2.337048487476E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 6 @@
- DIAM 2.968689942058 0 0 0 1 ""
+ DIAM 2.732721332479E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 7 @@
- DIAM 7.756596492341 0 0 0 1 ""
+ DIAM 7.083216402633E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 8 @@
- DIAM 8.235503256722 0 0 0 1 ""
+ DIAM 7.661171935127E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 9 @@
- DIAM 8.614180423963 0 0 0 1 ""
+ DIAM 7.975346528622E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 10 @@
- DIAM 8.897143382106 0 0 0 1 ""
+ DIAM 8.214106759964E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 11 @@
- DIAM 9.260378215721 0 0 0 1 ""
+ DIAM 8.661276580549E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 12 @@
- DIAM 9.751495009914 0 0 0 1 ""
+ DIAM 9.053176866185E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 13 @@
- DIAM 9.962365837886 0 0 0 1 ""
+ DIAM 9.299313074138E+000 0 0 0 1 ""
@@ 6016226.zmx, surface 14 @@
- DIAM 1.095041643186E+1 0 0 0 1 ""
+ DIAM 1.009341757011E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 15 @@
- DIAM 1.277385888502E+1 0 0 0 1 ""
+ DIAM 1.137999115889E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 16 @@
- DIAM 1.276887594344E+1 0 0 0 1 ""
+ DIAM 1.142824339003E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 17 @@
- GLAS ___BLANK 1 0 1.465 9.03E+1 0 0 0 0 0 0
- DIAM 1.297244130564E+1 0 0 0 1 ""
+ GLAS ___BLANK 1 0 1.456 9.03E+1 0 0 0 0 0 0
+ DIAM 1.169698640916E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 18 @@
- DIAM 1.322936243974E+1 0 0 0 1 ""
+ DIAM 1.230147997229E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 19 @@
- DIAM 1.408852668481E+1 0 0 0 1 ""
+ DIAM 1.301739922929E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 20 @@
- DIAM 1.407471287732E+1 0 0 0 1 ""
+ DIAM 1.300200171095E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 21 @@
- DIAM 1.459234215736E+1 0 0 0 1 ""
+ DIAM 1.343367582833E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 22 @@
- DIAM 1.478253846021E+1 0 0 0 1 ""
+ DIAM 1.360109595222E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 23 @@
- DIAM 1.484208763838E+1 0 0 0 1 ""
+ DIAM 1.369725783655E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 24 @@
- DIAM 1.445326426148E+1 0 0 0 1 ""
+ DIAM 1.341503802821E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 25 @@
- DIAM 1.429419589868E+1 0 0 0 1 ""
+ DIAM 1.322216806866E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 26 @@
- DIAM 1.35216816989E+1 0 0 0 1 ""
+ DIAM 1.261875616203E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 27 @@
- DIAM 1.322604297409E+1 0 0 0 1 ""
+ DIAM 1.225466135008E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 28 @@
- DIAM 1.199417576318E+1 0 0 0 1 ""
+ DIAM 1.128204522186E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 29 @@
- DISZ 1.452364299047E+1
- DIAM 1.154101361201E+1 0 0 0 1 ""
+ DISZ 1.480771881567E+001
+ DIAM 1.064046121083E+001 0 0 0 1 ""
@@ 6016226.zmx, surface 30 @@
- DIAM 7.997618813119E-2 0 0 0 1 ""
+ DIAM 5.789255680581E-002 0 0 0 1 ""
```

</details>

## 6744570

Isono 2004, phone camera lens, example 1. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/6744570), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/6744570.pdf), commit e09b9ecb7a244cd7e9feae6589fb59857931df78

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| **Surface 5, aspheric term A10** | 4.8166e-34 | **4.8166e-4** | **Printed in the patent.** Table 1 prints A10 = 0.48166 × 10⁻³, which is 4.8166e-4. The exponent had an extra 3. <br><sub>Column 10, Table 1, surface r5</sub> |

*Table 1: A10 of surface r5*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/6744570-t.png" alt="Table 1: A10 of surface r5" width="551">

*Fig. 5C: distortion of example 1*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/6744570-fig.png" alt="Fig. 5C: distortion of example 1" width="723">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| Distortion at the edge of the image (height 4.4) | about −9% | **−2.6%** | about −2.5%, read from Fig. 5C |

The image edge is at a field of about 32°. The file itself stops at 30°, where the distortion goes from −7.7% to −3.1%. The focal length does not change.

<details>
<summary>All 13 changed lines in 6744570a.zmx</summary>

```diff
@@ 6744570a.zmx, surface 1 @@
- DIAM 1.633897336516 0 0 0 1 ""
+ DIAM 1.633899480823E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 2 @@
- DIAM 1.173844888044 0 0 0 1 ""
+ DIAM 1.173847249043E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 3 @@
- DIAM 7.32377658097E-1 0 0 0 1 ""
+ DIAM 7.323798449409E-001 0 0 0 1 ""
@@ 6744570a.zmx, surface 4 @@
- DIAM 1.341030346344 0 0 0 1 ""
+ DIAM 1.341031322539E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 5 @@
- PARM 5 4.8166E-34
- DIAM 1.694668386395 0 0 0 1 ""
+ PARM 5 4.8166E-4
+ DIAM 1.730328270183E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 6 @@
- DIAM 1.86762446084 0 0 0 1 ""
+ DIAM 1.993516495564E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 7 @@
- DIAM 2.506697509295 0 0 0 1 ""
+ DIAM 2.827686817811E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 8 @@
- DIAM 2.614999610329 0 0 0 1 ""
+ DIAM 2.977707707189E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 9 @@
- DIAM 3.272408433012 0 0 0 1 ""
+ DIAM 3.571887282263E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 10 @@
- DIAM 3.580924793291 0 0 0 1 ""
+ DIAM 3.817566624129E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 11 @@
- DIAM 3.773661310526 0 0 0 1 ""
+ DIAM 3.934288807637E+000 0 0 0 1 ""
@@ 6744570a.zmx, surface 12 @@
- DIAM 4.013905104842 0 0 0 1 ""
+ DIAM 4.077776560345E+000 0 0 0 1 ""
```

</details>

## 7301707

Shafer 2007, lithography lens, first example. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7301707), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/7301707.pdf), commit bc645f57bf87338302da5b3aafd1c1e2c52ef7e2

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| **Wavelength, all 24 slots** | 0.55 µm | **0.193 µm** | **Printed in the patent.** The patent gives the refractive indices for 193 nm. Zemax fills all 24 slots; only the first is used. <br><sub>Column 10, lines 15 to 21</sub> |
| **Surface 63, material** | WATER from the glass catalog | **index 1.4368** | **Printed in the patent.** Table 1 prints Water with index 1.43680000. <br><sub>Column 11, Table 1 continued, row 63</sub> |
| **Surface 63, thickness of the water** | 1.7936 | **1.99981835** | **Printed in the patent.** Table 1 prints 1.999818350. <br><sub>Column 11, Table 1 continued, row 63</sub> |
| **Aperture setting** | entrance pupil diameter 1000 | **NA 0.275 at the object** | **Printed in the patent.** The patent gives an NA of 0.275 at the first object. The old setting came to 0.228. <br><sub>Column 13, lines 30 to 33</sub> |
| **Aperture stop** | surface 20 | **surface 55** | **Worked out from the patent.** The patent puts the stop in lens group LG9, between its two subgroups, but does not give a surface number. Surface 55 is the only flat dummy surface there. With the stop on it, the traced half diameter is 120.98, and Table 1 prints 120.985. <br><sub>Column 9, lines 11 to 14; column 11, Table 1 continued, row 55</sub> |
| **Ray aiming** | off | **on (real rays)** | **Ray tracing setting.** Not in the patent. The stop is now deep inside the lens, so without ray aiming the rays would not fill it correctly. |

*Table 1. Columns: lens, surface, radius, thickness, material, index, half diameter*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/7301707-t.png" alt="Table 1. Columns: lens, surface, radius, thickness, material, index, half diameter" width="633">

*NA 0.275 at the object and 1.1 at the image*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/7301707-na.png" alt="NA 0.275 at the object and 1.1 at the image" width="441">

*Indices are for 193 nm*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/7301707-nm.png" alt="Indices are for 193 nm" width="432">

*The stop is in lens group LG9*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/7301707-stop.png" alt="The stop is in lens group LG9" width="442">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| NA at the image | 0.91 | **1.10** | 1.1 |

The traced beam agrees with the half diameters in Table 1 within 1% on 55 of 64 surfaces. The other nine, surfaces 25 to 31, 39 and 40, come out 2 to 8% wider. There is no explanation for that yet. The library’s own variant 7301707-spherical is not changed and still has the old settings.

<details>
<summary>All 94 changed lines in 7301707.zmx</summary>

```diff
@@ 7301707.zmx, header @@
- ENPD 1.0E+3
- RAIM 0 0 1 1 0 0 0 0 0
- WAVM 1 5.5E-1 1
- WAVM 2 5.5E-1 1
- WAVM 3 5.5E-1 1
- WAVM 4 5.5E-1 1
- WAVM 5 5.5E-1 1
- WAVM 6 5.5E-1 1
- WAVM 7 5.5E-1 1
- WAVM 8 5.5E-1 1
- WAVM 9 5.5E-1 1
- WAVM 10 5.5E-1 1
- WAVM 11 5.5E-1 1
- WAVM 12 5.5E-1 1
- WAVM 13 5.5E-1 1
- WAVM 14 5.5E-1 1
- WAVM 15 5.5E-1 1
- WAVM 16 5.5E-1 1
- WAVM 17 5.5E-1 1
- WAVM 18 5.5E-1 1
- WAVM 19 5.5E-1 1
- WAVM 20 5.5E-1 1
- WAVM 21 5.5E-1 1
- WAVM 22 5.5E-1 1
- WAVM 23 5.5E-1 1
- WAVM 24 5.5E-1 1
+ OBNA 2.75E-1 0
+ RAIM 0 2 1 1 0 0 0 0 0
+ WAVM 1 1.93E-1 1
+ WAVM 2 1.93E-1 1
+ WAVM 3 1.93E-1 1
+ WAVM 4 1.93E-1 1
+ WAVM 5 1.93E-1 1
+ WAVM 6 1.93E-1 1
+ WAVM 7 1.93E-1 1
+ WAVM 8 1.93E-1 1
+ WAVM 9 1.93E-1 1
+ WAVM 10 1.93E-1 1
+ WAVM 11 1.93E-1 1
+ WAVM 12 1.93E-1 1
+ WAVM 13 1.93E-1 1
+ WAVM 14 1.93E-1 1
+ WAVM 15 1.93E-1 1
+ WAVM 16 1.93E-1 1
+ WAVM 17 1.93E-1 1
+ WAVM 18 1.93E-1 1
+ WAVM 19 1.93E-1 1
+ WAVM 20 1.93E-1 1
+ WAVM 21 1.93E-1 1
+ WAVM 22 1.93E-1 1
+ WAVM 23 1.93E-1 1
+ WAVM 24 1.93E-1 1
@@ 7301707.zmx, surface 1 @@
- DIAM 6.136885414225E+1 0 0 0 1 ""
+ DIAM 6.452603839388E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 2 @@
- DIAM 6.269262808609E+1 0 0 0 1 ""
+ DIAM 6.632899263010E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 3 @@
- DIAM 6.36024496484E+1 0 0 0 1 ""
+ DIAM 6.783041645275E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 4 @@
- DIAM 6.434826433233E+1 0 0 0 1 ""
+ DIAM 6.873631329130E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 5 @@
- DIAM 6.406818685649E+1 0 0 0 1 ""
+ DIAM 6.928269537367E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 6 @@
- DIAM 6.210100373848E+1 0 0 0 1 ""
+ DIAM 6.770966294930E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 7 @@
- DIAM 6.089686035676E+1 0 0 0 1 ""
+ DIAM 6.712581807562E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 8 @@
- DIAM 6.060017048561E+1 0 0 0 1 ""
+ DIAM 6.760009644276E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 9 @@
- DIAM 6.202942510753E+1 0 0 0 1 ""
+ DIAM 6.788755001461E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 10 @@
- DIAM 8.221267940552E+1 0 0 0 1 ""
+ DIAM 9.215537153116E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 11 @@
- DIAM 9.05731876519E+1 0 0 0 1 ""
+ DIAM 1.072126062774E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 12 @@
- DIAM 9.328465645882E+1 0 0 0 1 ""
+ DIAM 1.091070412209E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 13 @@
- DIAM 9.167654627848E+1 0 0 0 1 ""
+ DIAM 1.079663612409E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 14 @@
- DIAM 8.939682133692E+1 0 0 0 1 ""
+ DIAM 1.065618016975E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 15 @@
- DIAM 7.992214209831E+1 0 0 0 1 ""
+ DIAM 9.443149788114E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 16 @@
- DIAM 7.246251530074E+1 0 0 0 1 ""
+ DIAM 9.033157074420E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 17 @@
- DIAM 6.013314112679E+1 0 0 0 1 ""
+ DIAM 7.064450963483E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 18 @@
- DIAM 4.639889143412E+1 0 0 0 1 ""
+ DIAM 5.832981314360E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 19 @@
- DIAM 3.943210262831E+1 0 0 0 1 ""
+ DIAM 5.707980413822E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 20 @@
- STOP
- DIAM 2.992959970599E+1 0 0 0 1 ""
+ DIAM 4.156079995358E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 21 @@
- DIAM 3.630826388442E+1 0 0 0 1 ""
+ DIAM 3.797247361608E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 22 @@
- DIAM 4.570675815897E+1 0 0 0 1 ""
+ DIAM 4.751299989589E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 23 @@
- DIAM 7.464333818668E+1 0 0 0 1 ""
+ DIAM 7.538748976167E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 24 @@
- DIAM 8.131482222068E+1 0 0 0 1 ""
+ DIAM 8.191808822455E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 25 @@
- DIAM 9.550506391496E+1 0 0 0 1 ""
+ DIAM 9.644522657175E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 26 @@
- DIAM 9.521132664388E+1 0 0 0 1 ""
+ DIAM 9.615898017172E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 27 @@
- DIAM 9.450332665781E+1 0 0 0 1 ""
+ DIAM 9.543044522136E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 28 @@
- DIAM 9.359254417237E+1 0 0 0 1 ""
+ DIAM 9.454736027234E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 29 @@
- DIAM 7.62166634049E+1 0 0 0 1 ""
+ DIAM 7.763794983482E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 30 @@
- DIAM 6.900431821232E+1 0 0 0 1 ""
+ DIAM 7.112444238187E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 31 @@
- DIAM 5.567844394657E+1 0 0 0 1 ""
+ DIAM 5.899877017258E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 32 @@
- DIAM 4.571074412409E+1 0 0 0 1 ""
+ DIAM 4.926547342339E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 33 @@
- DIAM 4.063210815002E+1 0 0 0 1 ""
+ DIAM 4.668193290905E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 34 @@
- DIAM 4.493644046358E+1 0 0 0 1 ""
+ DIAM 4.838684538660E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 35 @@
- DIAM 5.215731413471E+1 0 0 0 1 ""
+ DIAM 5.296990087899E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 36 @@
- DIAM 6.410832547947E+1 0 0 0 1 ""
+ DIAM 6.370892984553E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 37 @@
- DIAM 7.236387538458E+1 0 0 0 1 ""
+ DIAM 7.152701880689E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 38 @@
- DIAM 7.580697885354E+1 0 0 0 1 ""
+ DIAM 7.495832595509E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 39 @@
- DIAM 8.35795098823E+1 0 0 0 1 ""
+ DIAM 8.364575626756E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 40 @@
- DIAM 8.313007632586E+1 0 0 0 1 ""
+ DIAM 8.339749314705E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 41 @@
- DIAM 7.62208608613E+1 0 0 0 1 ""
+ DIAM 7.856558948014E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 42 @@
- DIAM 7.165850110736E+1 0 0 0 1 ""
+ DIAM 7.497536656216E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 43 @@
- DIAM 5.218167359446E+1 0 0 0 1 ""
+ DIAM 5.740569092512E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 44 @@
- DIAM 4.663986550646E+1 0 0 0 1 ""
+ DIAM 5.205356901567E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 45 @@
- DIAM 4.30969697876E+1 0 0 0 1 ""
+ DIAM 5.129769852814E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 46 @@
- DIAM 3.980221049702E+1 0 0 0 1 ""
+ DIAM 4.940059945447E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 47 @@
- DIAM 4.059825135256E+1 0 0 0 1 ""
+ DIAM 4.976566209780E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 48 @@
- DIAM 5.327067871854E+1 0 0 0 1 ""
+ DIAM 7.803157828392E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 49 @@
- DIAM 5.775305544769E+1 0 0 0 1 ""
+ DIAM 7.947313153952E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 50 @@
- DIAM 6.77395414006E+1 0 0 0 1 ""
+ DIAM 8.579150347863E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 51 @@
- DIAM 7.966772945359E+1 0 0 0 1 ""
+ DIAM 1.070730249595E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 52 @@
- DIAM 8.862831926302E+1 0 0 0 1 ""
+ DIAM 1.107897301093E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 53 @@
- DIAM 9.869323826557E+1 0 0 0 1 ""
+ DIAM 1.212941149248E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 54 @@
- DIAM 1.026819803925E+2 0 0 0 1 ""
+ DIAM 1.225652168197E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 55 @@
- DIAM 1.069987139173E+2 0 0 0 1 ""
+ STOP
+ DIAM 1.209847170873E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 56 @@
- DIAM 1.074034467904E+2 0 0 0 1 ""
+ DIAM 1.219570192523E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 57 @@
- DIAM 1.071089786609E+2 0 0 0 1 ""
+ DIAM 1.217086890411E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 58 @@
- DIAM 1.018210404746E+2 0 0 0 1 ""
+ DIAM 1.134843113365E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 59 @@
- DIAM 9.70647268782E+1 0 0 0 1 ""
+ DIAM 1.102854741853E+002 0 0 0 1 ""
@@ 7301707.zmx, surface 60 @@
- DIAM 8.409170004599E+1 0 0 0 1 ""
+ DIAM 9.146495300218E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 61 @@
- DIAM 7.592592621818E+1 0 0 0 1 ""
+ DIAM 8.510800794853E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 62 @@
- DIAM 6.51764080195E+1 0 0 0 1 ""
+ DIAM 7.031042279991E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 63 @@
- DISZ 1.793624588334
- GLAS WATER 0 0 1.5 4.0E+1 0 0 0 0 0 0
- DIAM 1.519610941404E+1 0 0 0 1 ""
+ DISZ 1.99981835
+ GLAS ___BLANK 1 0 1.4368 0 0 0 0 0 0 0
+ DIAM 1.566571693513E+001 0 0 0 1 ""
@@ 7301707.zmx, surface 64 @@
- DIAM 1.325693203831E+1 0 0 0 1 ""
+ DIAM 1.325024973562E+001 0 0 0 1 ""
```

</details>

## 9201224

Kubota 2015, projector zoom, first embodiment. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/9201224), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/9201224.pdf), commit 373fc3f21f1a5fb33d5eb81034264ee3b7501d5f

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| **Surface 2, aspheric terms** | −4.6774e-6, −7.3181e-9, −1.6602e-11, −3.9824e-14 as r², r⁴, r⁶, r⁸ | **the same numbers as r⁴, r⁶, r⁸, r¹⁰** | **Printed in the patent.** Table 2 prints them as C4, C6, C8 and C10, and the formula in the patent uses them with H⁴ to H¹⁰. They were entered one place too early. <br><sub>Column 6, Table 2; formula in column 5, lines 60 to 62</sub> |
| **Surface 10, aspheric terms** | 2.5045e-5, −1.8521e-7, 8.1282e-10, −3.7046e-11 as r², r⁴, r⁶, r⁸ | **the same numbers as r⁴, r⁶, r⁸, r¹⁰** | **Printed in the patent.** Same mistake, same source. <br><sub>Column 6, Table 2; formula in column 5, lines 60 to 62</sub> |
| **Surfaces 1 to 4, semi-diameters** | 15.33, 12.66, 12.04, 11.54 | **16.04, 13.27, 12.31, 11.79** | **Not in the patent.** Follows from the corrected aspheres: the beam is wider here. These four have solve code 3, not the automatic code 0. Code 3 appears to be Zemax’s “maximum over all zoom positions”. |

*Table 2: the columns are C4 to C10*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/9201224-t.png" alt="Table 2: the columns are C4 to C10" width="689">

*The formula: C4 goes with H⁴*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/9201224-eq.png" alt="The formula: C4 goes with H⁴" width="440">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| Longitudinal spherical aberration, wide angle, edge of the pupil | −1.30 mm | **0.004 mm** | not given |

One file holds the three zoom positions 9201224a, b and c, so this corrects three designs. At image height 11.2 the distortion at wide angle is now −1.4%, the same as read from the patent’s plot.

<details>
<summary>All 15 changed lines in 9201224.zmx</summary>

```diff
@@ 9201224.zmx, surface 1 @@
- DIAM 1.533027690449E+1 3 0 0 1 ""
+ DIAM 1.604360000000E+001 3 0 0 1 ""
@@ 9201224.zmx, surface 2 @@
- PARM 1 -4.6774E-6
- PARM 2 -7.3181E-9
- PARM 3 -1.6602E-11
- PARM 4 -3.9824E-14
- PARM 5 0
- DIAM 1.266373224377E+1 3 0 0 1 ""
+ PARM 1 0
+ PARM 2 -4.6774E-6
+ PARM 3 -7.3181E-9
+ PARM 4 -1.6602E-11
+ PARM 5 -3.9824E-14
+ DIAM 1.326800000000E+001 3 0 0 1 ""
@@ 9201224.zmx, surface 3 @@
- DIAM 1.203644103829E+1 3 0 0 1 ""
+ DIAM 1.230800000000E+001 3 0 0 1 ""
@@ 9201224.zmx, surface 4 @@
- DIAM 1.154491858192E+1 3 0 0 1 ""
+ DIAM 1.178700000000E+001 3 0 0 1 ""
@@ 9201224.zmx, surface 10 @@
- PARM 1 2.5045E-5
- PARM 2 -1.8521E-7
- PARM 3 8.1282E-10
- PARM 4 -3.7046E-11
- PARM 5 0
+ PARM 1 0
+ PARM 2 2.5045E-5
+ PARM 3 -1.8521E-7
+ PARM 4 8.1282E-10
+ PARM 5 -3.7046E-11
@@ 9201224.zmx, surface 15 @@
- DIAM 1.32925290652E+1 0 0 0 1 ""
+ DIAM 1.154087807989E+001 0 0 0 1 ""
```

</details>

## 10281683

Yao 2019, phone camera lens. [Patent at the USPTO](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10281683), [copy in this library](https://github.com/nzhagen/LensLibrary/blob/main/patent_files/10281683.pdf), commit 92d40bbfc9827e5629ec24b3671e91b934ce6deb

| Change | Before | After | Reason |
| --- | --- | --- | --- |
| **Surface 15, last radius of lens 6** | 1.799 | **1.7799** | **Printed in the patent.** Table 1 prints 1.7799 for surface 14, which is surface 15 in the file. A 7 was left out. <br><sub>Column 10, Table 1, surface 14</sub> |

*Table 1: surface 14 has radius 1.7799*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/10281683-t.png" alt="Table 1: surface 14 has radius 1.7799" width="483">

*Table 3: focal length 4.51*

<img src="https://raw.githubusercontent.com/jremillard/LensLibrary/f32b802d232ef5a6dc559c5ac79aca4901bb5c96/10281683-f.png" alt="Table 3: focal length 4.51" width="441">

**What the corrected lens gives**

| Result | Before | After | Patent |
| --- | --- | --- | --- |
| Focal length | 4.69 | **4.71** | 4.51 |
| Largest distortion up to 20° | 2.2% | **2.1%** | about 1.9%, read from Fig. 4 |

This is the weakest case. The printed radius is clear, but the focal length moves slightly away from the 4.51 in Table 3. The patent’s own Table 1 gives 4.71, so the patent does not agree with itself. The patent also has A18 and A20 terms on the last four aspheres. They don’t fit in Zemax’s even asphere, so they are still missing.

<details>
<summary>All 15 changed lines in 10281683.zmx</summary>

```diff
@@ 10281683.zmx, surface 1 @@
- DIAM 1.912113465488 0 0 0 1 ""
+ DIAM 1.912113465488E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 2 @@
- DIAM 1.548143231221 0 0 0 1 ""
+ DIAM 1.548143231221E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 3 @@
- DIAM 1.375 0 0 0 1 ""
+ DIAM 1.375000000000E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 4 @@
- DIAM 1.376650254124 0 0 0 1 ""
+ DIAM 1.376650254124E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 5 @@
- DIAM 1.318656724094 0 0 0 1 ""
+ DIAM 1.318656677662E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 6 @@
- DIAM 1.253795865375 0 0 0 1 ""
+ DIAM 1.253795737149E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 7 @@
- DIAM 1.255507887872 0 0 0 1 ""
+ DIAM 1.255515096557E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 8 @@
- DIAM 1.256704450285 0 0 0 1 ""
+ DIAM 1.256712961931E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 9 @@
- DIAM 1.260750233094 0 0 0 1 ""
+ DIAM 1.260767430700E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 10 @@
- DIAM 1.169058669188 0 0 0 1 ""
+ DIAM 1.169090063332E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 11 @@
- DIAM 1.194759269663 0 0 0 1 ""
+ DIAM 1.194775948529E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 12 @@
- DIAM 1.098920486369 0 0 0 1 ""
+ DIAM 1.099003227852E+000 0 0 0 1 ""
@@ 10281683.zmx, surface 13 @@
- DIAM 9.941387574279E-1 0 0 0 1 ""
+ DIAM 9.947056591584E-001 0 0 0 1 ""
@@ 10281683.zmx, surface 15 @@
- CURV 5.558643690939411000E-001 0 0 0 0 ""
+ CURV 5.618293162537E-001 0 0 0 0 ""
@@ 10281683.zmx, surface 18 @@
- DIAM 1.75060652652 0 0 0 1 ""
+ DIAM 1.757329706350E+000 0 0 0 1 ""
```

</details>

## lens_properties_list.txt

| Design | Column | Before | After | Reason |
| --- | --- | --- | --- | --- |
| 895045a | focal length | 93.2 | **101.1** | As traced after the fix. The patent gives 100. |
| 895045b | focal length | 79.4 | **100.0** | As traced after the fix. The patent gives 100. |
| 2031792a | focal length | 66.5 | **66.0** | As traced after the fix. The patent gives 66.0. |
| 2031792b | focal length | 78.9 | **76.0** | As traced after the fix. The patent gives 75.7. |
| 10281683 | focal length | 4.69 | **4.71** | As traced after the fix. The patent’s Table 3 gives 4.51. |
| 6016226 | NA | 0.56 | **0.62** | The NA in the patent, column 4. |
| 7301707 | NA | 0.68 | **1.10** | The NA in the patent, column 13. |

## Limits

- The files were edited as text and checked by ray tracing in Optiland. They have not been opened in Zemax.
- `prescription_files` and `layout_images` still show the old values, because they have to be made again in Zemax.
- 1975678, 2050024 and 4505553 also differ from their patents, but it isn't clear which side is right, so they are unchanged.

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_017xYsSdaiq4ysfv8FiHrRc5
