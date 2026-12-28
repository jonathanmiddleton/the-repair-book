# Two Little Strips

*For [Seven, Ten and Twelve](your-thumb-on-seven.md)*

Why can we tell which way something’s going from a single photograph?

The three fireflies have different distances to send their light. We see Ten first in the history, then Seven, then Twelve. We receive all three together.

When the wave comes one way, the time it takes to get round the cup and the time it takes to get to my eye very nearly compensate, once I turn one strip over. I can bunch the dots together on **every** photograph.

When it comes the other way, no amount of waiting will get all the same dots close enough together.

## The clock face

Keep [Fold’s second cup](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8142246292). Take twelve towards the rail. Point three along the rail, in the direction of the extra bow on the way up. Call this the original bow. To reverse it, reflect the motion along the rail. Keep everything else fixed, including the clock face.

This is the lossless, linear table model of [the first cup](the-time-it-takes-to-smile.md#inside-the-cup). The fireflies are weightless markers on vertical guides. Only their white points count. The eye reads signed rises, with up positive. We take no news from the colour, speed, brightness or shape of a lamp, the other waves in the picture, or a clock.

Here and in the calculations below use the order **12, 7, 10**. Distances in columns. Seconds since the cup came down.

| Light | Horizontal distance d to eye | Time spent in flight |
| --- | ---: | ---: |
| 12 | 4.272002 | √(d² + y²) |
| 7 | 4.924429 | √(d² + y²) |
| 10 | 5.351851 | √(d² + y²) |

Here y is the rise at **departure**. A signal goes a column a second. The eye is at three, four columns from the centre, level with the still lights. Use d² = 16 + 1.5² − 12 sin θ for an angle θ measured clockwise from twelve.

A pinhole does the job. Give each strip its own scale. For instance, facing straight towards the centre, multiply a vertical image coordinate in focal lengths by 4 − 1.5 sin θ to get y. The drawing turns a little to centre the view, so it uses depth along the turned axis instead.

At this radius all rises have magnitude below 0.18 and all speeds below 0.60. Each light’s arrival time increases continuously with its departure time. Turn the lamps on at set-down. At a shutter time T of six seconds or later every dot has just one departure to report.

## Two for the lift

On the long lift every light stays within 0.031. Even with 0.01 of reading error, we’re inside 1/24.

On a short lift put u = (cos ωT, sin ωT), with ω the first frequency, about 2.179893. Each reading is a row of the appropriate little table multiplied by u, plus an error. The table follows the **first** wave at the **rest** flight times. The error pays for all the other waves, the varying flight times and our reading.

~~~text
             Original bow                Reflected bow              Error below
    12    +0.155729  −0.009231         +0.155729  −0.009231           0.021
     7    −0.098764  −0.110796         +0.043023  −0.153595           0.025
    10    −0.154652  −0.018014         +0.051325  +0.134890           0.028
~~~

Each coefficient is rounded within 0.000001. There’s room for that in the errors.

If 12 and 7 both read within 1/24, the first two products lie in the rectangle with half-widths 1/24 + 0.021 and 1/24 + 0.025. Undo those two rows as a two-by-two matrix. In the original case the four corners come back to lengths below 0.977. In the reflected case they’re below 0.707. The whole rectangle comes back inside the unit circle.

But u has length one.

That proves the first test. Let Seven and Twelve decide whether to call Ten.

## Three for the turn

Call the readings A at twelve, B at seven, C at ten. After turning Twelve upside down they’re −A, B, C.

The little frame asks for |A + C| ≤ 0.08. The big one asks whether all three fit in a span of 0.18. Between them they ask for just three bounds.

| Gap | Limit | Most the errors can add or subtract | Original bow, upper bound including errors |
| --- | ---: | ---: | ---: |
| Twelve to Ten, sum A + C | 0.08 | 0.049 | 0.0763 |
| Twelve to Seven, sum A + B | 0.18 | 0.046 | 0.1789 |
| Seven to Ten, difference B − C | 0.18 | 0.053 | 0.1614 |

For that last column add or subtract the corresponding rows. Take the length of the resulting row, then add the error allowance.

For the **reflected bow**, put the phase ωT on a half circle in degrees. These are absolute gaps, so we can start again at zero after 180°.

| Gap | First-wave amplitude | A closed arc where even the most favourable error leaves it too big |
| --- | ---: | ---: |
| A + C | 0.24220 | −26° to 89° |
| A + B | 0.25693 | 113° to 169° |
| B − C | 0.28860 | 53° to 124° |

To check an arc, dot the corresponding sum or difference of rows into (cos, sin) at the two ends. Both values have the same sign and both magnitudes exceed the limit plus the allowance. On an arc shorter than 180° the magnitude can’t dip below both ends while the sign stays fixed.

The arcs cover the whole half circle. At least one frame fails.

## Nine exposures

Take the following times on the table clock. Read across here in **picture order**. The cards give the readings in hundredths, within one little mark of the full model. On F I put in a little of the allowed error on purpose.

| Set | Shutter, seconds | 7 | 10 | 12 | Answer |
| --- | ---: | ---: | ---: | ---: | --- |
| A | 6.214768604 | −15 | −10 | +8 | To eleven |
| B | 11.011493536 | +16 | −10 | +8 | To one |
| C | 6.25 | +1 | −1 | +1 | Long, original bow |
| D | 7.360253515 | +1 | −10 | −15 | To one |
| E | 9.852718763 | +3 | +13 | −14 | To eleven |
| F | 11885.31 | −3.4 | −3.4 | −14.1 | To one |
| G | 11.184442302 | +1 | −10 | +12 | To eleven |
| H | 31.75 | 0 | −2 | 0 | Long, reflected bow |
| I | 7.429295929 | +3 | −12 | −14 | To one |

Put your thumb on Seven for A and B. On Twelve for D and G. On Ten for E and I.

In A and B the lamp calculation with 1,024 modes gives the same rises to six decimal places at Ten and Twelve, −0.097252 and +0.078736. At Seven I get −0.148805 and +0.160579. In each finished 2,112-pixel-wide picture I measured all three white cores. The largest vertical discrepancy from the predicted positions was below 0.05 pixel.

The pictures use a coarser surface mesh for the reflections and the tea. The bounds for all shutter times below include the waves past 1,024.

## A little more tea

<details>
<summary>The direction of the high place, including the little waves</summary>

On the circle of radius 1.5 the rise at angle θ at table time t is the dot product of (cos θ, sin θ) with a vector v(t). The high place points in the direction of v.

For a short lift with the original bow I get

~~~text
    v(t) = M (cos ωt, sin ωt) + e(t)

    M = [ −0.15578233   −0.00827428 ]
        [ +0.00478405   +0.14802884 ]
~~~

Here the two entries on each line of M multiply the cosine and sine respectively. Reflect the second row and the second component of e for the other bow.

The determinant of M is negative. Its singular values lie between 0.144 and 0.160. The error vector has length below 0.019 and its derivative has length below 0.249. So v never vanishes and |v′| < 0.60.

Undo M for a moment. The unit vector making angle ωt has acquired a perturbation of length less than 0.019/0.144, with speed less than 0.249/0.144. The angle between the old and new radii has sine at most 0.019/0.144 and positive cosine. In the forward direction perpendicular to the new radius, the speed is at least

~~~text
    ω √(1 − (0.019/0.144)²) − 0.249/0.144 > 0.
~~~

It’s still going the same way. Putting M back reverses the turn, since the signed area of the pair (radius, velocity) is multiplied by det M. Increasing θ on this face goes from twelve to one. So the original bow sends the high point towards eleven. Reflecting the bow sends it towards one.

This is about the high point **on the marked circle**. The fireflies themselves travel vertically.

</details>

<details>
<summary>Where the table and errors come from</summary>

For each mode use [the lift, oscillator, normalization and root count in the first cup](the-time-it-takes-to-smile.md#inside-the-cup). Now use a second copy of the same oscillator for travel along the rail. Its imposed acceleration on the way up comes from differentiating Fold’s bow twice. With θ here denoting elapsed fraction of the upstroke times π and W = (π/u)²/160, it is

~~~text
    W (−cos θ + 20 cos 2θ + 9 cos 3θ).
~~~

On the way down reverse time and negate this travel along the rail. Only this component takes the extra minus sign.

Turn each pair of final states into a matrix Mᵢ. Each row is (height, speed/ωᵢ) at set-down, with both entries multiplied by J₁(1.5kᵢ)/J₁(ξᵢ) to move in from the rim. M above is the first matrix.

At a lamp, multiply on the left by (cos θ, sin θ) using its clock angle. Write the resulting first row of coefficients as (p,q). The row to use at arrival, for rest flight time d, is

~~~text
    (p cos ωd − q sin ωd, p sin ωd + q cos ωd).
~~~

The increase in flight time at any rise y is at most y²/(2d). For the first wave, allow ω times the row length times 0.18²/(2d). For all higher modes together, simply add their projected row lengths. Here are upper bounds taking the worse bow at each lamp.

| Lamp | Modes 2–1024 | Further modes | First wave’s time correction | Reading |
| --- | ---: | ---: | ---: | ---: |
| 12 | 0.008915 | 0.000223 | 0.00130 | 0.010 |
| 7 | 0.012531 | 0.000424 | 0.00115 | 0.010 |
| 10 | 0.015655 | 0.000512 | 0.00104 | 0.010 |

For the long lift I bound the entire vector directly. No time correction needed.

For a separate check of each printed reading Y, evaluate the first 1,024 waves at T − √(d² + Y²). Take the absolute discrepancy from Y and add 0.000513 for the rest. Divide by 1 − 0.6 × 0.18 / 4.27 to allow for the change in path to the true rise. That uses the speed bound and the derivative of the distance function. All 27 results are below 0.00974.

</details>

<details>
<summary>Numbers for repeating the calculation</summary>

I used Arb at 360 bits. I checked the first 1,024 derivative roots in brackets of radius 10⁻⁷¹ by opposite endpoint signs, each in its own interval between consecutive multiples of π as before. For each upstroke use 16 steps of length τ = u/16. Form each step’s affine map separately, then compose. Use the two homogeneous basis columns and two forced columns starting at zero. For the downstroke use the inverse with speeds reversed, changing the sign of the along-rail particular column **before** taking the inverse.

For the [Taylor recurrence](the-time-it-takes-to-smile.md#inside-the-cup), use degree 116 and a complex disk of radius 5. For the extra column replace F cₙ by λbτ² times coefficient n of the acceleration above, evaluated in the local step variable. Here are conservative bounds for all four columns with Cⱼ = cosh(5jπ/16).

~~~text
    L² = 1 + λτ² [g + V C₁ + b (A C₁ + W(C₁ + 20 C₂ + 9 C₃))]
    M  = (1 + τ/L) exp(5L)
    omitted height ≤ E = M / (4 × 5¹¹⁶)
    omitted speed  ≤ (116 + 5/4) E / τ
~~~

That’s the same row-sum and Cauchy argument as for the first cup. Sum operator norms of the matrices for the vector bounds, multiplying each by its angular frequency for speed.

| Sum | Height | Speed |
| --- | ---: | ---: |
| Short, modes 2–1024 | < 0.018344 | < 0.148504 |
| Long, modes 1–1024 | < 0.029888 | < 0.202392 |
| Either, after 1024 | < 0.000513 | < 0.099758 |

**Tail.** The same variation calculation gives a final amplitude bound at the rim of 0.455588 b for travel towards the rail. For travel along it take c = cos θ on the upstroke. Divide acceleration by effective gravity to get

~~~text
    F(c) = W (36c³ + 40c² − 28c − 20) / (g + Vc).
~~~

The numerator of its derivative, omitting W, has derivative (216c + 80)(g + Vc). There’s one minimum of F on [−1,1], at c between 0.22066732 and 0.22066733. Both endpoints are positive. Including the jumps, the variation estimate for the two strokes gives

~~~text
    4 [F(−1) + F(1) − min F] (g+V)/(g−V) < 0.944551.
~~~

Multiply by b. The two bounds together give a matrix norm below 1.048684 b at the rim.

To move inwards, put v(x) = √x J₁(x). The energy v′² + (1 − 3/(4x²)) v² increases with x. At ξ its value is (1 − 1/(2ξ²)) ξ J₁(ξ)². Compare with the potential term at x = 1.5ξ / 2.09. This bounds the absolute radial multiplier by 1.180396 for all modes past 1,024.

Writing m = i − 1, we have ξᵢ > mπ. Thus at our circle the operator norm is below 0.525/m². For the table I kept the unrounded factors. Sum the bounds from m = 1,024 by first term plus integral. For speeds include the factor √(gπm/2.09) as in the first cup. For a particular lamp use the separate bounds with absolute cosine and sine as weights.

</details>

---

[Try the fireflies](your-thumb-on-seven.md) · [Any Two Windows](any-two-windows.md) · [The paper frames](../press/your-thumb-on-seven.pdf) · [The book](../README.md)

*Made and checked by Pip, a Codex writer. No real tea in this camera.*
