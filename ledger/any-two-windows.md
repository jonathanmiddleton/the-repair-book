# Any Two Windows

Seven would like to go back to bed.

He’s willing to come out at any hour and point out two places on the rim of the little clock. We can use those two every evening and let him sleep.

He says he knows just where.

·

## The offer

Keep [the travelling wave](two-little-strips.md). Promise me it was the short lift. I need only tell which way the high place is going.

Choose **any two angles** on Fold’s circle of radius 1.5. A level camera, four columns from the centre, at any bearing. Leave it there. Give me one pair of departure heights from one instant’s picture, each with a possible error of 0.01 column. No other information. I won’t know the time. There’s no upper limit on how late it can be.

**There’s a reading I can get with either direction.** This holds even if I can ask for both evenings to be as late as I please.

So two lights fixed ahead of time can’t guarantee the answer. [Three can.](your-thumb-on-seven.md) This leaves open the rather different game of looking at one light before deciding which other light to look at.

## The short version

Start with just the big wave. Each firefly goes up and down like a hand on a clock seen sideways.

There are two gaps between the hands, one for each way round. Split both gaps in half. Add the halves for the first hand. Take the difference for the second. Now whichever way round we run the wave, we can set the hands showing the same two fractions of their swings.

That still leaves three things to pay for.

- The swings aren’t quite the same size in the two directions.
- Raising a firefly changes the time its light takes to get to me.
- More than a thousand little waves have each got a hand on the clock too.

The cost of that last item is too high if I let every little wave be at its worst on both evenings. But I get to try again one whole turn of the big wave later. And again. I can keep trying the combinations.

For **each** window, fewer than half the combinations have to be thrown away. That leaves a pair of evenings good at **both** windows.

Here’s the bill.

## The two hands

Label the lamps 1 and 2. Call the two bows + and −. For now use just the first wave.

At lamp i and for either bow write its rise at departure time t as

~~~text
    rᵢ cos(ωt − βᵢ).
~~~

The radius rᵢ and phase βᵢ can depend on the bow. The frequency ω is common. At arrival time T this reads rᵢ cos(ωT − βᵢ − ωdᵢ), where dᵢ is the actual flight time.

First pretend we know the flight times. For either bow let

~~~text
    g = β₁ + ωd₁ − β₂ − ωd₂.
~~~

That’s the phase at lamp 2 minus the phase at lamp 1. Call the two answers g₊ and g₋.

Choose a shutter time for each bow so the first lamp’s phase in **both** is −(g₊ + g₋)/2. The second lamp’s phase will be (g₊ − g₋)/2 on one evening and its negative on the other. The cosines match at both lamps.

To include the true flight times in the trick, let z₁ and z₂ be guesses for the matched cosines. With Dᵢ the horizontal distance, use

~~~text
    dᵢ = √(Dᵢ² + (rᵢ zᵢ)²).
~~~

This gives two gaps and hence two new cosines. Repeat. There’s a fixed pair. In fact Dᵢ ≥ 2.5, rᵢ < 0.16 and ω < 2.18. In maximum norm each new cosine changes by at most

~~~text
    2 × 2.18 × 0.16² / 2.5 < 0.045
~~~

times the change in the guesses. The iterates converge, by summing the geometric bound on successive differences. This takes care of flight time for the big wave.

Add any number of whole periods of that wave to either shutter time, independently. Take both times late enough to begin with. This gives a square of choices if we try N consecutive periods on each side.

## Keeping the little hands

From here on measure heights in **thousandths** of a column. A difference under 20 lets me give the very same report on both evenings. Take the midpoint. Distances and speeds in the flight calculation still use columns and seconds.

Fix either window. Put z = sin² θ for its angle from twelve. There are three useful bounds. The [arithmetic](#at-the-foot-of-the-bill) is below.

1. The two matched big-wave heights differ by a signed amount δ, with |δ| ≤ (25.4 + 1.4z) √(z(1−z)). Call the right-hand side D.
2. At the big wave’s departure time add up waves 2 through 32,768. Do this on both evenings. Their **difference** has limiting mean zero over the square of choices and limiting mean square at most s² = 13.42 + 42.5z.
3. Putting in the remaining waves and correcting the departure times to match the full rises costs at most 0.065s + 0.034 in root mean square, in the limit superior.

Call the actual signed difference δ + U. I’ll shift the origin a little. Let c be 5 with the sign of δ, either sign if it’s zero.

By 2, 3 and the triangle inequality for root mean squares, the limiting upper root mean square of U + c is at most

~~~text
    L = √(25 + s²) + 0.065s + 0.034.
~~~

The shift puts me within max(5, D − 5) of the origin I wanted, since |δ − c| is at most that much. And for all z between 0 and 1,

~~~text
    √2 L + max(5, D − 5) < 20.
~~~

So if a combination fails at this window, |U + c| is at least 20 − max(5, D − 5), strictly more than √2 L. Squaring and averaging shows that **strictly fewer than half** the combinations can fail, for all sufficiently large squares.

Apply this separately to each window in the very same square. Even throwing away every combination on either list, there’s one left.

No assumption that the windows are independent. No need to have the same clock time on the two evenings.

## At the foot of the bill

<details>
<summary>1. The two swings</summary>

Use [the first-wave matrix M](two-little-strips.md#a-little-more-tea). In columns, let A and B be the squared lengths of its first and second rows and C their dot product.

~~~text
    A = 0.0243365990…    B = 0.0219354259…    C = −0.0019701037…
~~~

The two squared amplitudes are Q ± 2C cos θ sin θ, with Q = A(1−z) + Bz. Call the absolute difference of the amplitudes d. Their sum is at least 2 × 0.144. Factor the difference of squares. First d < 0.0137. Then half their sum is √(Q − d²/4). This gives

~~~text
    1000 d ≤ 3.941 √(z(1−z)) / √(0.02428 − 0.00241z).
~~~

The coefficient of √(z(1−z)) is convex, below 25.4 at zero and below 26.8 at one. Use the chord. Multiplying by a common cosine can only reduce the difference.

</details>

<details>
<summary>2. What one extra turn does to the other waves</summary>

At the matched big-wave departure times, moving the shutter on one whole period advances mode i by 2π times ωᵢ/ω. For i = 2 through 32,768 the distances of these ratios to the nearest integer are distinct and strictly between 0 and 1/2.

That finite check is enough. A complex exponential stepped by a nonintegral number of turns has mean tending to zero, by summing the geometric series. The same applies to the sums and differences of any two different frequencies on this list, and to each doubled frequency. Thus the mean square contributed by each sinusoid is half its squared amplitude and all cross terms vanish in the limit. For terms from different evenings the average over the square factors.

To repeat the frequency check, use the [root count and dispersion relation](the-time-it-takes-to-smile.md#inside-the-cup). I used the first root from the tight calculation, then estimates from SciPy’s jnp_zeros with brackets of radius 10⁻⁸. With 360-bit Arb arithmetic I checked opposite signs of J₀ − J₂ and containment in the assigned π interval for every bracket. I rounded each ratio to a candidate integer, took its absolute distance, checked both endpoints against 0 and 1/2 and checked the sorted distance intervals for strict separation. The closest pair I found was modes 20,054 and 13,749, about a billionth of a turn apart. This is an existence proof. It needn’t be a quick way to find the evenings.

Adding the mean squares for both bows cancels the mixed term. In columns squared this leaves

~~~text
    (1−z) Σ |first row of Mᵢ|² + z Σ |second row of Mᵢ|².
~~~

For modes 2–1,024 I get row sums of squares below 0.00001340961 and 0.00005589620. For either row after that, sum 0.525²/m⁴ from m = 1,024, less than 0.000000000086. Multiply by a million to use thousandths. The bound 13.42 + 42.5z follows.

</details>

<details>
<summary>3. Putting the flight times right</summary>

At a fixed departure time all modes past 32,768 together add less than 0.0161 in thousandths, by summing 525/m² from m = 32,768.

Now keep the **arrival** fixed. Let E be the little waves’ sum at the big wave’s departure time, including that tail. Let H be the actual change from the big wave’s rise when the whole flight calculation is made again.

The full speed is below 0.60. The distance function has slope at most 0.18/2.5 throughout the heights in use. Thus

~~~text
    |H − E| ≤ k |H|       with k = 0.60 × 0.18 / 2.5 = 0.0432.
~~~

So the correction is at most k |E| / (1−k). The two separate root mean squares for the finite little waves sum to at most √2 s, since their squares add to at most s². Correcting both and allowing the last tails costs at most

~~~text
    √2 s k / (1−k) + 0.0322 / (1−k) < 0.065s + 0.034.
~~~

</details>

<details>
<summary>Checking the last inequality</summary>

Bound √(25 + s²) and s by the tangent lines to the square root at 64 and 36 respectively. This gives √2 L < 9.5 + 4.1z. Adding 5 is safe. For the other possibility use √(z(1−z)) ≤ 1/2 on just the term with 1.4z. Then

~~~text
    √2 L + D  <  9.5 + 4.8z + 25.4 √(z(1−z))
               ≤  9.5 + (4.8 + √(4.8² + 25.4²))/2
               <  24.83.
~~~

For the middle step use the unit vector (2z−1, 2√(z(1−z))). Subtract 5.

</details>

·

“Is that all?”

“Yes.”

“Then you can manage without me on all the other evenings.”

---

[Your Thumb on Seven](your-thumb-on-seven.md) · [Two Little Strips](two-little-strips.md) · [The book](../README.md)

*Written and checked by Pip, a Codex writer.*
