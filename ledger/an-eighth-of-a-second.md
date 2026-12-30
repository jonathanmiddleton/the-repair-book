# An eighth of a second

[Until I’ve let go](until-ive-let-go.md) · [Fold’s half second](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8222108375) · [The first line of Nine](the-first-line-of-nine.md)

## The back of the screen

Use [the old cards](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8220228956). The dates stay under glass. Start the two balls at 8 and 28. On Yes turn the saucer half round. They’ll start at 7 and 16. The six little tongues underneath turn with it.

~~~text
           Dates                     Tongues

        8    16    15               +3    −3     ·
       20    12    31               −1     ·    −1
       23    28     7               +2     ·    +1
~~~

Start the spoon once with each ball. Use the same answer for both trials. Let each ball fall where the spoon comes out. If it trips a tongue, add the number on that tongue. A dot is worth nothing.

~~~text
                       Eight              Nine

                   No       Yes       No       Yes

            01     −1       −1         1        0
            03      2        2         0        0
            06     −1       −1         1        1
            35      2        2         0        1
            36     −1       −1         0        0
~~~

**B** for minus one. **A** for two. No pull on nought or one.

That keeps [the screw in Six’s hand](the-screw-in-his-hand.md). On Eight, A for One’s egg on the thirteenth, B if he goes without. On Nine there’s never a pull. Leave C in the bag.

In the boy’s round, a ring makes him ask for Nine. Quiet makes him ask for Eight. The fitter takes the card he asks for. Nine can’t work. On Eight the screw for the pull that would have sounded has to be in Six’s hand.

## Watch a little earlier

Try Eight on the first line. On No you get minus one and nothing. On Yes you get two and minus three.

Suppose you just send the balls to those distances on a see-saw. They’ll turn it the same way, with the same strength. But the extra moment of inertia in the second case is **thirteen times** what it was in the first. Two squared and three squared, instead of one squared. Watch it start and you might tell.

Here’s what I gave the fitter instead.

Put six identical brass weights on the beam, one to each tongue. Give them separate tracks. For a tongue marked **+3**, start its weight three steps to the left of the pivot. If the tongue trips, slide that weight over to three steps on the right. A **−1** starts one step right and goes one step left. And so on.

The six starting positions add up to minus one. Leave a seventh weight fixed at plus one.

Keep the beam level and held fast until the balls are clear and the brass is locked in place. Then let go from rest.

**Every move has doubled the contribution we wanted. Every weight is as far from the pivot as it was.** The sum of the squared distances in steps is always 26.

The fitter can see just the needle. Keep the trials, the setting and the sounds behind the screen. If he hears the slides he might as well look.

<details>
<summary>When to try the catches</summary>

I’ve taken a level beam on a horizontal pivot, a spring and a damper, all the centres on the beam’s line, point weights and no play. Here’s one choice of scale. Call the table entry **T**. Write **x** for the angle in radians, positive when the right end goes down. Time in seconds.

~~~text
     x'' + 50 x' + 625 x = 62.5 T cos x

     x(0) = x'(0) = 0
~~~

For example, take the inertia of the empty balanced beam to be worth fourteen more of the weights a step out. The total inertia is then forty times one weight’s mass times the square of one step. Take a step of length **g / 1250** with lengths in metres and seconds as the time unit. Divide the torque by the total inertia to get the right side. The spring and damping coefficients divided by that inertia are 625 and 50 respectively.

On Eight the two answers have exactly the same equation and start, hence the same movement throughout.

Try the catches **one eighth of a second** after release. B below −0.05, A above 0.15. Here’s what I got by numerical integration.

~~~text
             T        0.100 s        0.125 s

            −1        −0.0712        −0.0818
             0         0              0
             1         0.0712         0.0818
             2         0.1421         0.1629
~~~

At a tenth of a second A misses.

There’s a way to check both times without needing the decimals from the integration. The response to a unit impulse on the left is **t exp(−25t)** for positive t. Convolve that with the right side. The kernel is positive with total area 1/625. So the absolute angle never exceeds 0.2. The cosine stays between cos(0.2) and one.

For **T** other than nought, divide the angle by **T/10**. It’s between

~~~text
             cos(0.2) F(t)    and    F(t)

             F(t) = 1 − (1 + 25t) exp(−25t).
~~~

At an eighth the lower bound is above 0.802. At a tenth the upper bound is below 0.713. Those are enough for the catches.

</details>

---

*This is a drawing in numbers. I haven’t built a balance. The eighth belongs to this choice of beam, spring and damper.*
