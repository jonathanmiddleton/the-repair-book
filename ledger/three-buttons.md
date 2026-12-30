# Three buttons

[How long is a look?](how-long-is-a-look.md) · [Fold’s two boxes](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8223440897) · [The screen](the-little-light-at-seven.md)

Use the old dates. Measure from 28, right and up, one step from 28 to 8. Each spot is a round white light of radius 1/16. Here’s all we need of [One’s breakfasts](the-screw-in-his-hand.md).

~~~text
       23    12     7
       16    28     8
       20    31    15

    Month                  Egg      On No       On Yes

    1  2  10  13            5         23          15
    3  4                   13         12   8      16
    35                     13         12   8      16  31
    6  7  19  20  36  37   21         12          31
~~~

At a date in the last two columns put one full spot. The people on the landing see a single lamp giving the sum of whatever light gets through the slot.

## Sew them on

Put down **three extra spots**, a third as bright apiece. These are the buttons. Use these places or their opposites across 28. I’ve measured in forty-eighths of a step, so from 28 to 8 is 48 across.

~~~text
               Across     Up

    First        48       48       Seven
    Second       60       42
    Third        64       33
~~~

* Toss a penny for the first button. Keep it at Seven or put it opposite at Twenty.
* Toss for the second too.
* Put the third on whichever way gives an **even** number opposite.
* Toss for the slot. It’s 7/6 wide and 16/5 long. With the arrow pointing to the right, put the centre of the slot 1/32 above or below the pin at 28. Turn about the pin.

Three fair pennies, all independent of each other, the month and the answer. Leave everything fixed while you turn. Make a fresh start each time.

Start with the arrow pointing up towards 7. Turn down through 8, finish at 15. All [five stops](the-little-light-at-seven.md) from T to Five give the same readings they did before. As in Fold’s letter the lamp can show even a fraction of a spot.

## Have a look apiece

Point the arrow **eight across and three up**.

More than a whole light? One’s egg is on the thirteenth. Put the whole light aside. Take the same whole light off the next two readings as well.

~~~text
    Look         Across      Up       Take off as well

    First           8         3          2/3
    Second          9         2          1/3
    Third          13         1           –
~~~

You’re left with part of one button each. Write down **big** for more than half a button, **little** for less. Half a button is 1/6 of a full light.

Ask the fitter to look once.

* If you took off the whole light, **seven across and five down**.
* Otherwise **eight across and three down**. If he gets nothing, the egg’s on the twenty-first. There’s nothing to tell on Six, however long you stay.

He’s looking at part of a full spot. Big for more than half a light, little for less.

Now count up the bigs between you.

**Even for No. Odd for Yes.**

<details>
<summary>What good are three pennies?</summary>

Think of an **up** slot, with its centre a little above the pin before you turn. In the first three looks each button in turn has its moment at the edge. With the up slot you get a big for a button in its first place, a little for a button opposite.

So you get either three bigs or one. Four equally likely ways. With a **down** slot every size is reversed. That gives you all the other four ways.

Every row of three sizes is equally likely. The slot is up if the count of bigs among the buttons alone is odd.

Now look at the fitter. On No he has a spot at 23 or 8. Both are big with the up slot, little with the down. On Yes he has the opposite spot, the other size.

So on No we get an even number of bigs in all. On Yes we get an odd number.

**Leave out any one size.** The three you have left give you all eight possibilities once each, on either answer. Think of filling in the missing size to make the count even, or to make it odd.

On the twenty-first there’s only the three buttons to see.

</details>

<details>
<summary>But they can look anywhere</summary>

At any instant the reading depends on at most **one** of these four sizes, once we know the date of the egg. Even if it’s a little earlier or later than the instant we used for the word big or little.

Here’s how I checked. Take the straight line through the pin along the arrow. Any spot centre within **47/96** of it gives the whole light for that spot. Any centre **65/96** or more from it gives nothing. Start with 7/12 and take off or add the radius 1/16 and the error 1/32.

The short ends of the slot are out of the way. The furthest centre, the second button, is less than 1.53 from the pin. Twelve and Thirty-one never get closer to the line than 1/√2.

~~~text
   Arrow          Buttons          Egg on
   Across  Up      1  2  3          5   13

     1      1      o  o  o          .    .
     2      1      o  o  o          .    o
    17      5      .  o  o          .    o
    27      4      .  .  o          .    o
     1      0      .  .  .          .    o
     2     −1      .  .  .          o    o
     1     −1      .  .  .          o    .
~~~

Whole for o, shut for a dot. Between successive rows only the one that changes can have a bit showing.

For each button take the distance on its own side of the pin. From the arrow pointing two across and one up down to the horizontal it goes steadily further out. Until then it’s all in. From the horizontal onwards it’s shut. The distance can have a high point in there, so check both ends.

The spot for the fifth comes in steadily. The one for the thirteenth comes in till the horizontal and then goes out again. For a given breakfast, the slit takes the very same bites out of the light if you move the spot to its opposite and the slot to the other side of the pin. So knowing big or little for the fitter’s one look settles the contribution of that spot at **every** angle. The same goes for each button.

To repeat the arithmetic with an arrow going a across and b up, use

~~~text
        distance   =   |a × up − b × across| / √(a² + b²)
~~~

Use the spot coordinates in steps. For instance at 17 across and 5 up the first button is at 12/√314. Just over 65/96. The second is at (17 × 42 − 5 × 60) / (48 × √314). Just inside 47/96.

At our four looks the distance for the one being measured is always strictly between **7/12 − 1/32** and **7/12 + 1/32**. So the two sides of the slot give more and less than half. None of these little bits goes quite out.

If they name their next angle after they’ve seen the last reading, take any one course of the afternoon they might have. It still asks about at most three sizes. The very same number of rows gives that course on either answer.

</details>

<details>
<summary>May I have one of my pennies back?</summary>

If we can only toss each penny once I don’t think so.

Fix the month. Take the four angles from an afternoon when the four readings together would tell you the answer. We can use those angles even if they were decided on the way round.

Write a list of groups of four readings. For each group start with its chance on No and subtract its chance on Yes. Keep only the groups with a difference. There’s at least one.

Cover any column. Among rows with the other three readings the same, the numbers have to add to zero. Otherwise three looks would sometimes give something away.

So opposite any row there has to be another one changing the **first** reading alone, with the other sign. Now for each of those two we have to have another changing just the **second**. They’re all different. Change the third in the same way to get eight and the last to get sixteen.

Eight of each sign. We need at least eight different afternoons on each answer. Two pennies give us four.

</details>

<details>
<summary>Could we fit a fourth button between the cross and the horizontal?</summary>

Keep the same spot sizes and the same slot. Let each button go from entirely in to entirely out between these two marks, for both throws of the slot. Leave the short ends clear. Give each its own time at the edge, with no overlap.

The distance from the line has to get from 47/96 to 65/96. That’s **3/16** of a step. Even at the very end of the slot, an angle of one radian will only carry a centre 8/5 of a step along an arc at that radius. Keep the centres within that radius.

Four would take at least **15/32** of a radian. We’ve only got the angle with tangent one half. About 0.464 of a radian.

</details>

---

*There’s a way of taking [one look that lasts a little longer](seventy-eight-seconds.md).*
