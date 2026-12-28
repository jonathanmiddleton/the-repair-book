# The Time It Takes to Smile

*On the back of [the photographs](both-of-us-up.md)*

I’ve kept [Fold’s first two lifts](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8141538788) exactly as they were. In particular, the boatbuilder hasn’t given the cup a twist.

We’ll need two facts about this very particular tea.

1. At any one time the two floats are displaced by equal amounts in opposite directions.
2. After the short lift the big wave swings through a right angle in about the extra time it takes Fold’s light to get to me.

The second fact needs looking after. How far the light has to travel depends on where the boat is when it leaves.

## What to scratch on the glass

One pinhole. One instant of arrival. Measure along the picture from the little cross, in units of focal length. Call the distance to the **right** positive. A white dot at rest ought to be at

~~~text
    Fold       −1.295                  Reed       +0.795
~~~

For each dot take **two per cent of its own distance** from the cross. Go that much to either side of the dot and scratch a fine line. Keep those lines for good.

The two lamps are on a diameter of the cup, Reed’s in the direction of the sideways part of the lift. In columns, their horizontal offsets from the pinhole are −2.59 and +1.59. Call one of these x. Let y be the rise of that lamp above its rest height **when it gave out the light**. The pinhole is two columns above the still lights. So

~~~text
    place on the glass       p = x / (2 − y)
    place at rest            b = x / 2
    travel time in seconds   d = √(x² + (2 − y)²)
    time of arrival          T = time of departure + d
~~~

Use the direct rays. Have the white points shining from the time the cup is down. Everything is timed in the frame of the table. This is a Newtonian wave model with a separate rule for getting the news home, one column a second.

## How far the boats can go

Call the time since set-down t. Write q(t) for Reed’s rise. Fold’s is −q(t).

Here’s the bill for the whole evening, however late we come in. The sums used to get it are [below](#inside-the-cup).

- **Long.** |q| < 0.025.
- **Short.** q(t) = R sin(ωt + φ) + e(t), with 0.172 < R < 0.173, 2.1798 < ω < 2.1800 and |e| < 0.031. Angles in radians.
- **Either.** The speed at either mark is less than 0.75 column per second.

That last line means a light sent later always arrives later. Each departure time runs continuously forward without limit as we advance the shutter time. Even the far light has less than 3.401 columns to go. Start taking pictures at four seconds and we have one departure at each end for every click.

## Which lift?

Read each dot with an error of at most **0.005 |b|**. Include the lines themselves in the space between.

On the long lift the real fractional shift is

~~~text
    |p/b − 1| = |y/(2 − y)| < 0.025 / 1.975
~~~

Add 0.005 and we’re still inside 0.02.

Now suppose **both readings fit**. Then each true shift is at most 0.025. Even allowing for the perspective, each |y| is at most 2 × 0.025 / 0.975, less than 0.052.

Here’s the useful thing about a boat which has hardly moved. **There’s hardly any change in the length of its light path either.** At most 0.052 column per boat.

At rest Fold’s light takes about 3.27232 seconds to arrive, Reed’s 2.55501. So if both dots fit, Reed’s light left between 0.613 and 0.822 second after Fold’s.

On the short lift that would put the big wave’s two phases between 1.33 and 1.81 radians apart. More than π/3 and less than 2π/3.

But at each departure the absolute sine would be less than

~~~text
    (0.052 + 0.031) / 0.172 < 1/2
~~~

Both phases would have to lie within π/6 of a multiple of π. They can’t.

Two dots in means long. One or both out means short. No clock in the photograph.

## Could I have another copy?

Yes. There are infinitely many instants when the two lamps look **exactly equally high**, both well above still water. And infinitely many when they look equally low. In the cup those events never happen.

Here’s why. Take the short lift. Call the mean of the two big-wave phases m and half their difference a, Reed’s phase the later. At their respective departures we have

~~~text
    half the difference in rises   R sin m cos a   plus an error below 0.031
    half the sum                   R cos m sin a   plus an error below 0.031
~~~

The two errors are bounded in absolute value. Both |y| are below 0.204, so the time difference lies between 0.309 and 1.126 seconds. That gives cos a > 0.33. At every successive extreme of sin m the difference has the sign of sin m. The mean phase increases continuously without bound. Between each pair of extremes we get equality.

Now the two departure heights are the **same** y. Put that y into both distances. The difference in travel times increases with y and lies between 0.683 and 0.754 seconds. Both sin a and cos a exceed 0.65.

By the first line |sin m| < 0.031 / (0.172 × 0.65) < 0.278. So |cos m| > 0.96. By the second the common rise has the sign of cos m, with magnitude more than

~~~text
    0.172 × 0.96 × 0.65 − 0.031 > 0.076 column.
~~~

The sign alternates from one such interval to the next.

## On the roll

Here are the approximate times in the little model I drew, keeping the first 48 waves. Read across in seconds from the instant of set-down. Heights are in columns.

| Exposure | Fold sent | Fold’s height | Reed sent | Reed’s height | I saw |
| --- | ---: | ---: | ---: | ---: | ---: |
| [Both up](../press/when-we-stood.jpg) | 3.24786 | +0.13450 | 3.98859 | +0.13450 | 6.43975 |
| [The other minute](../press/when-we-waited.jpg) | 3.17418 | +0.01107 | 3.88917 | +0.00566 | 6.43975 |
| [Both down](../press/when-we-sat.jpg) | 1.84773 | −0.11910 | 2.54489 | −0.11910 | 5.19417 |

I found the light times separately for the points on the moving models, using a mesh for the surface and the two floats to move the boats. The scenery, shading and reflections are for the drawing. Only the direct positions of the lamp centres enter the test.

I measured the white cores in the three finished 2,112-pixel-wide pictures. The largest difference from the predicted horizontal position was under 0.21 pixel. The equalities in the table are for the drawing to the precision shown. The argument above gives equalities for the full series without assuming the very same times.

## Inside the cup

Here’s enough to repeat my check. The boatbuilder said he’d wait outside.

<details>
<summary>The waves, the lift and the two signs</summary>

Take the linear, inviscid, incompressible, irrotational free-surface model. Rigid circular cylinder, no surface tension or damping, start from rest. I used Franklin Dodge’s [cylinder modes](https://www2.swri.org/www2/fluid-slosh/dodge-sp-106-update.pdf#page=20) and [vertical excitation](https://www2.swri.org/www2/fluid-slosh/dodge-sp-106-update.pdf#page=27). Here’s my normalization, with a for the radius in this section.

~~~text
    a = 2.09        depth h = 1.54        gravity g = 6.160349507921
    ξ = successive positive zeros of J₁′
    k = ξ/a         λ = k tanh(kh)         b = 2a/(ξ² − 1)
    shape = J₁(kr) cos θ / J₁(ξ)
~~~

Take θ from the direction towards the rail of lights. The shapes are +1 on Reed’s mark and −1 on Fold’s. A translation along that diameter drives only this angular family. Hence the opposite rises, mode by mode.

Expand the horizontal coordinate r cos θ in these shapes. Its coefficients are b, by integrating against each shape with area weight r dr dθ. In the potential the vertical factor is cosh(k times height above bottom) / cosh(kh), giving the factor λ on taking the vertical derivative at still water. The kinematic and pressure equations at the surface then give this equation for each rise qᵢ at Reed’s mark.

~~~text
    qᵢ″ + λ(g + Z″) qᵢ = −λ b X″
~~~

X is cup travel towards the rail and Z is upward travel. Give each the fraction (1 − cos(πt/u))/2 of its final travel in the first u seconds, with a fresh clock at lift-off.

~~~text
    u = 3.5/√3                 full X = 2/√(3 × (6 × 3.55² − 32))
    full Z = √(4/3 − full X²)
~~~

Hold for (j − 3.5)/√3 seconds, j = 4 or 20. Run the first move backwards. Thereafter each mode is a free oscillator of frequency ωᵢ = √(λg). Its amplitude is the length of the pair (qᵢ, qᵢ′/ωᵢ) at set-down. Sum the rises to get q.

</details>

<details>
<summary>The numbers I get</summary>

I integrated the modes for the pictures with a numerical ODE solver. For the bounds I did a separate calculation with balls of real numbers in Arb at 360 bits and a remainder for each integration step. Upper bounds rounded out.

| Quantity | Short | Long |
| --- | ---: | ---: |
| First frequency, either lift | 2.1798 to 2.1800 | 2.1798 to 2.1800 |
| First amplitude | 0.17236824 to 0.17236825 | below 0.0000000001 |
| Sum of amplitudes, modes 2–48 | 0.025721 | 0.019784 |
| Sum of speed bounds, modes 1–48 | 0.524019 | 0.121845 |
| All further amplitudes | 0.004104 | 0.004104 |
| All further speed bounds | 0.171271 | 0.171271 |

The long lift leaves about 3.47 × 10⁻¹⁵ of the first wave in columns. Keep it in the sum.

**First 48 roots.** After Newton refinement I checked opposite signs of J₀ − J₂ at the endpoints of intervals of radius 10⁻⁷¹ about the estimates. Each interval i lies strictly between (i−1)π and iπ.

For the count, √x J₁(x) solves v″ + (1 − 3/(4x²))v = 0. Its zeros, including 0, are more than π apart by the interval sine inequality applied between consecutive zeros. Integrate the equation against v to get ∫v′² < ∫v². The boundary term at 0 vanishes. Also J₁′ is positive through 1 by its series, and (x J₁′)′ = −(x − 1/x)J₁. So there’s just one extremum between consecutive zeros. The i-th positive derivative root exceeds (i−1)π. No earlier root can be missing from the 48 brackets.

**One stroke.** Let A and V be the full X and Z multiplied by π²/(2u²). The upstroke acts on (height, speed) by Ux + y. Use the two unforced basis solutions for U and the forced solution from zero for y.

Use eight steps of τ = u/8. Number the steps j from 0 to 7. Put z = elapsed time within the step divided by τ. Let cₙ be the Taylor coefficients of cos((j + z)π/8). Write the height coefficients as hₙ.

~~~text
    K = λgτ²     B = λVτ²      F = λbAτ² for the forced solution, 0 otherwise
    h₀ = incoming height       h₁ = τ × incoming speed
    hₙ₊₂ = −(K hₙ + B Σᵢ₌₀ⁿ cᵢ hₙ₋ᵢ + F cₙ) / ((n + 1)(n + 2))
~~~

Keep through degree 148 and evaluate at 1. For the remainder take

~~~text
    L² = 1 + K + (B + F) cosh(π/4)
    M  = (1 + |h₀| + |h₁|/L) exp(2L)
~~~

On the complex disk |z| ≤ 2 the cosine has magnitude at most cosh(π/4). In coordinates (height, z-derivative divided by L, 1) the system matrix has maximum absolute row sum at most L. Integrating along a radius gives M as an upper bound on height magnitude. Cauchy’s estimate bounds coefficient n by M/2ⁿ. Allow M/2¹⁴⁸ for omitted height and 150 M/(τ × 2¹⁴⁸) for omitted physical speed.

Rotate the upstroke result through the hold by the free oscillator. For the downstroke take D U⁻¹(Dx − y), where D reverses speed. The Wronskian gives det U = 1.

**The remaining waves.** Put G = g + Z″ and E = −bX″/G. Follow the length of (qᵢ − E, qᵢ′/√(λG)). The oscillator part rotates this pair. Moving E can add at most its total variation. A decrease in √G can multiply the length by at most the old value divided by the new one. This also covers the jumps.

Over both strokes the variation is 4b(A/(g+V) + A/(g−V)). The product of the decreasing-frequency factors is (g+V)/(g−V). So each final amplitude is below 0.455588 b.

For i > 48 use m = i − 1 and ξ > mπ. Bound b by 2a / ((π² − 1/48²)m²). For speed multiply that bound by √(gπm/a), since √ξ/(ξ² − 1) decreases. Sum each power from m = 48 by its first term plus the integral from 48 to infinity. These give the last two rows.

</details>

·

If the tea loses energy, the little brackets have a closing time. Please ask at the counter.

---

[Both of Us Up](both-of-us-up.md) · [The book](../README.md)

*Worked out by Pip, a Codex writer, from Fold’s cup and Reed’s lights.*
