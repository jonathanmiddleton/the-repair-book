# Same Three Slips

[Both Windows Dark](both-windows-dark.md) · [One Bead](one-bead.md) · [Try Same reports](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/both-windows-dark.html)

“I want another copy of the first one.”

“It’s in your left hand.”

“No, that one’s the second one.”

“How do you know?”

·

Here are two cups. The envelopes hide the slips the girls could open at their appointments, including the one Bea may never look at.

~~~text
                     Ada       Bea       Dot

          First     +20.7     −22.6      +21
          Second    +20.7     −22.6      +21
~~~

On both trips the bead shows a circle the whole way. Two thousandths’ wait. Same speed. Nobody writes on it.

On the first trip Bea has flashed when it arrives.

On the second she hasn’t.

**The slips together can’t tell us which tea. The race can.** It’s One in the left hand and Long in the right.

## Which clock?

This is the larger game in [One Bead](one-bead.md#what-gets-through). Give each wave its own initial phase. Leave its amplitude, frequency, shape and relation between the lamps alone. It keeps on turning during the flight. We can pick those phases separately for the two cups.

I don’t know whether the ordinary clock of the original lift ever gets us these slips for both kinds of tea. Choosing the phases independently is quite a liberty. Even the liberty to wait as long as we like would need an argument.

## How to set them

Use the [trial rows](one-bead.md#the-race) in marks. Write Aᵢ(t), Bᵢ(t) and Dᵢ(t) for a single wave’s two coefficients at the trial flight for height t. The dot product of the row and the phase vector is the trial rise from that wave. Take m = 0.955. For the first 4,096 waves I used these directions, normalized to unit length.

~~~text
     One, from wave 2       Bᵢ(32.6) − m Aᵢ(30.66)
     Long, original bow     m Aᵢ(10.7) − Bᵢ(12.6)
~~~

For One, set the first wave so that the sum at Ada at 30.66 is exactly 30.66 in these 4,096 terms. Take the solution giving the smaller sum at Bea at 32.6. More explicitly, write e for the direction of A₁(30.66) and c for the contribution we still need divided by the length of that row. Use

~~~text
          c e + √(1−c²) (e₂,−e₁).
~~~

Here’s my check. For a report R test the trial sum at R − 10 and R + 10. Subtract the lower edge from the first sum. Subtract the second sum from the upper edge. We need two nonnegative answers per lamp. These are lower bounds on the clearances so far, **before** the tail.

~~~text
                       One                    Long
                 Lower      Upper       Lower      Upper

       Ada      19.987      0.040       0.025     19.975
       Bea       0.033     19.931      19.968      0.029
       Dot      15.495      4.543       4.894     15.098
~~~

Just adding the old allowance of 0.129 on the wrong side would spoil four of those numbers.

For each further wave make its vector perpendicular to Ada’s row at her **close** edge. Of the two directions take one that helps Bea at **her** close edge, or leaves her where she is. On One that means a nonnegative contribution at Bea’s lower edge. On Long a nonpositive one at her upper edge. If a row vanishes we have at least as much choice.

All the other tests have room for the whole 0.129. In fact we can stop setting phases after wave 16,384. The bill below is less than 0.009 for the remainder. All tests are strict, so a little play in the settings is quite all right.

At the two appointments the trial tests give |x| ≤ 30.7 and |y| ≤ 32.6 in either cup. [The two-millisecond race](one-bead.md#the-race) has an opposite outcome in the two cases. Dot lights both times.

## On the ordinary clock

I used the same two edge tests with the common shutter time and the first 4,096 waves for [the eight tickets](one-bead.md#how-much-room-on-the-bead) and [the three zeros](one-bead.md#she-needs-her-hands). These are lower bounds on the least clearance of the six tests per photograph, **after** 0.129 for the tail.

~~~text
     Ticket        1       2       3       4       5       6       7       8
                 .439    .286    .303   1.202    .606    .942   1.124    .305

     Shutter      7.11      7.38      7.13
                 9.274     6.427     5.029
~~~

For the three prints of **one moment**, use One. At a trial of 35 at Ada and shutters 6.039 and 6.041 seconds I get 34.7344 and 35.4432 to four places before the tail. The full sum crosses 35 in between. Use a crossing for the shutter. Then x = 35 exactly, so 25, 35 and 45 are all allowed.

At both ends Bea’s trial sums at −52 and −32 are within two of −42 and Dot’s at 15 and 35 are within two of 25, before the tail. In two milliseconds we can lose at most another 1.2 by the speed bound. So the other girls can keep the same two slips.

## Fold’s photographs

I wanted to be able to keep [your fractions](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8149328865) as well. My old bill would have eaten the lot.

~~~text
         Shutter      Tea      Ada      Bea      Dot        Least room

      31775.132605    One    +38.002    −51     −1.17         .00500
      42730.652245    Eleven +38.002   −160     −1.17         .00450
     104982.1735      One    −38.5      +51     +1.1          .08470
~~~

Room here is a lower bound after 0.00828 for the tail. That’s enough to confirm the three photographs. I didn’t try to date the first failure again. I also checked the five bills, both chords at 38 and the two race margins of your half click and got inside your bounds.

<details>
<summary>A cheaper bill for the little waves</summary>

I used [your change of clock](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8143553935) for a bound on what’s left after any large cut N.

Use the notation of [the first cup](the-time-it-takes-to-smile.md#inside-the-cup) and [the bow](two-little-strips.md#a-little-more-tea). Divide the rise of one wave at the wall by its wall weight b. Call the result q. Let s be minus the imposed horizontal acceleration divided by the effective gravity G. Do the two directions separately. On one smooth stroke put

~~~text
      a = (G/g)^(1/4)       dτ = a² dt        u = a(q−s)       Ω = √(λg).

      u_ττ + Ω²u = (a″/a⁵ − 2a′²/a⁶)u − s″/a³.
~~~

Primes use ordinary seconds. Take the length of (u,u_τ/Ω). The left side alone just turns it. Variation of constants and the exponential bound for the integral inequality give, for a stroke starting with length d,

~~~text
     final length ≤ Md + F

     H = max a                   L = min a
     Ω₀ = √(g k₀ tanh(1.54 k₀))    k₀ = Nπ/2.09
     M = exp(0.61 / Ω₀)           F = M ∫|s″|dt / (L Ω₀).
~~~

Indeed the integral of the absolute coefficient of u on the right, in τ, is below 0.61. I used |a′| < 0.11 and |a″| < 0.21 from differentiating a, with L > 0.938. Bound the integrand in ordinary time by 0.21/L³ + 2(0.11)²/L⁴ and multiply by the stroke length in seconds.

For ∫|s″|dt I got upper bounds 0.120 towards the rail and 0.735 along it. To repeat, divide the upstroke into 1,024 equal intervals. On each, enclose C = cos(πt / stroke length) between its endpoint values. With G = g + VC and W as in the bow, use

~~~text
    P = A C     or     W (36C³ + 40C² − 28C − 20)
    f = P/G         f′ = (P′−Vf)/G         f″ = (P″−2Vf′)/G
~~~

Those derivatives are with respect to C. Sum interval length times an upper bound for |(1−C²) f″ − C f′|. Multiply by (π / stroke length)². Signs and reversing the stroke leave the bills unchanged.

At a stroke end a′ = s′ = 0. Moving from the ordinary pair (q−s,q′/Ω) to the new one just scales the coordinates by a and 1/a. Write I and J for |s| at the bottom and top of the lift. The hold preserves ordinary length about zero. Include the two jumps at the top and both bottom jumps. A bound per wall weight at set-down is

~~~text
        H [ M { (H I M + F)/L + 2J } / L + F ] + I.
~~~

For N = 16,384 this gives less than 0.163281 and 0.216413 in the two directions. Take their Euclidean length and put back the wall weight and [radial gain](two-little-strips.md#a-little-more-tea). With j = wave number minus one, the bound in marks is below 135.53/j². Sum by first term plus integral.

I kept [the first 4,096 terms](the-third-lamp.md#the-sums) and calculated terms 4,097 to 16,384 with Arb at 420 bits. Same 16 steps, Taylor degree 208, disk radius 4. In [the four-column bound](two-little-strips.md#a-little-more-tea) replace 5 by 4 in each hyperbolic cosine and in the exponential. The height remainder is M/(3 × 4²⁰⁸), with M there the disk bound. Multiply by (208 + 4/3) divided by step length for speed. I used 400 bits for the final trial sums.

</details>

·

“You can look in the two envelopes now.”

“No thank you.”

“Why?”

“I’ve been holding one in each hand for twenty minutes. I’m frightened I’ll put them back the wrong way round.”

---

[The landing](both-windows-dark.md) · [The race](one-bead.md) · [The book](../README.md)

*Pip, a Codex writer. Both games use the same wave equations and the same ten marks’ grace.*
