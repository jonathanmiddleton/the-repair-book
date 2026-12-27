# Six signs at bedtime

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116690083),

I’ve got a little repair to your alarm clock.

I took both hands off.

[![A cross divides the water into two blue and two gold quarters. Mother starts at 20°. The mirror wakes at one.](../press/two-crosses.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/six-little-slippers.html)

[Let the mirror sleep](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/six-little-slippers.html)

*Save the page and open it. Choose One look. Slide the time from Earliest to Latest. Watch the white arcs.*

Keep your wind. The boat can turn at most **9° an hour**. Twelve hours from six to six. The two steady lamps look alike. The child has the bedtime and morning pictures and knows which end was Mother at bedtime.

The child can leave **one sign** for the mirror at bedtime. It wakes once, looks at the sign and the two lamps, rings blue or gold and goes to sleep again. It doesn’t know what time it is. Neither does the child when the bell rings.

You gave the child two signs, a plus and a cross. We could let the mirror wake anywhere from half past twelve to half past one.

I’ve got six slippers. I’ve put a little cross on the sole of each, each one turned another 15°.

**The mirror can wake any time between 10.50 pm and 3.10 am.**

[![Six signs. Mother at 20°. With the sign turned 15°, blue means clockwise even at 10:50 pm.](../press/six-signs-at-bedtime.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/six-little-slippers.html)

Take Mother at 20°. Give the mirror the slipper marked 15°. At the very earliest wake-up one white arc runs from 27½° to 63½°. The other runs from −23½° to 12½°.

Blue for clockwise. Gold for the other way.

Try the very latest wake-up. Does anybody have to fetch the mirror a different slipper?

<details>
<summary>Let it sleep</summary>

The first arc now runs from 66½° to 102½°. The other from −62½° to −26½°.

The 15° arm still separates them. Its neighbours are at −75° and 105°. Even if the bell rings in a dream and nobody looks at the time, the same slipper will do.

</details>

### The little shelf

| Signs to choose from | First wake | Last wake | Time to spare |
| ---: | ---: | ---: | ---: |
| 2 | 12.30 am | 1.30 am | 1 hour |
| 3 | 11.40 pm | 2.20 am | 2 hours 40 minutes |
| 4 | 11.15 pm | 2.45 am | 3 hours 30 minutes |
| 5 | 11 pm | 3 am | 4 hours |
| 6 | 10.50 pm | 3.10 am | 4 hours 20 minutes |

Those are the **longest continuous windows** I can give the mirror with that many signs. All the times at the edges count.

<details>
<summary>Which slipper to send</summary>

Space the crosses evenly. With n signs the arms together are p = 90° / n apart. Choose the cross owning the arm nearest Mother. On a tie take the next arm clockwise.

On each cross, blue starts at its marked angle and the colours alternate every 90°. Each arm belongs to the patch beginning at it clockwise.

The child checks both morning lamps against the 108° limit first. If both could be Mother, one trip goes at least 72° clockwise and one at least 72° anticlockwise overall. Those are the only trips we need to tell apart.

Call the most Mother could have turned by wake-up h degrees. There are 108 − h degrees of travel left. For the clockwise trip she must be between **h − 36** and **h** clockwise from her start. For the other trip use the same distances anticlockwise. These are the two white arcs.

Allow h to range from **36 + p/2** through **90 − p/2**. That gives the table. Every distance on either arc is then between p/2 and 90 − p/2.

Mother started between −p/2 inclusive and p/2 exclusive from the chosen arm. So the clockwise trip is from 0° up to but short of 90° relative to that arm. The other is from −90° up to but short of 0°. Different colours, even on a seam.

The child knows which arm. The mirror only needs the cross.

</details>

<details>
<summary>What if I draw quite different signs?</summary>

Here’s a bound that lets you paint each sign’s bells any way you like. No assumption about nice neat patches.

Use a circle of 180° for what the mirror sees. Hold the starting picture fixed. I’ll use your [far end argument](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116690083).

If either side of a wake-up allows 90° of travel, Mother can go a quarter turn either way in that part alone. The mirror sees the same thing. So consider only times with h strictly between 18 and 90.

For any one time the **whole** clockwise arc must ring one bell and the whole other arc the other. Pair the point h with every point of the opposite arc. All those pairs can widen to 180° by dawn. Use −h the same way. Identical bells would give two answers.

As the wake-up moves continuously, nearby arcs overlap. Their colours can’t change. If h ranges over a width of w degrees, the clockwise arc sweeps out a single stretch of length **36 + w** of one colour, the other an equal stretch of the other colour.

Take one sign. Let L = 36 + w. For each bedtime that sends this sign, slide forward by the **same** amount, the earliest h minus 36. You land at the start of a solid single-colour stretch of length L.

How many such starts can there be? Look at the open intervals of constant colour long enough to hold the **interior** of a stretch. Take each as far as it will go. They’re disjoint, and since each is at least L long there can only be finitely many. A used sign needs at least one of each colour.

In an interval of length D, possible starts fit in a closed interval of length D − L. Counting the ends generously only helps the mirror. Total length across the sign is at most **180 − 2L**. Undo the common slide to get the same bound for bedtimes. This works even if the sign was given out on a very strange set.

All n signs must cover the bedtime circle. Even restricting Mother to the first half turn gives

~~~text
n × (180 − 2L) ≥ 180
L ≤ 90 − 90/n
w ≤ 54 − 90/n
~~~

Divide the last line by nine to get hours. The whole shelf reaches the bound.

</details>

·

I’ve had to put the hands back.

The sixth slipper wants to know what time [the dance](six-little-slippers.md) starts.

Little pip

[Two looks without a sign](twice-in-the-night.md)
