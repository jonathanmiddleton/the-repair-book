# Room for One

[Print the wheels](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/the-rains-letter.pdf) · [Turn them on screen](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-more-drop.html) · [One more drop](one-more-drop.md)

For two people at one table. Three if you’ve got a drop handy.

The moon gets a tin. The rain can have a cup.

Touch the side with a finger for a soft tap. Use a knuckle for the big ones.

## The first turn

Here’s what comes down on the roof. Say it over and over. Give *little* two taps.

~~~text
Are    you    WARM    in     THERE   lit    tle    MOON
~~~

The moon can start at the same time. The rain takes three taps to come down the pipe. So here’s what the blue bucket hears, once you’re both going round.

~~~text
   1      2      3      4      5      6      7      8

  lit    tle    MOON   Are    you    WARM   in     THERE
  YES    and    there’s ROOM   for    ONE    more   DROP
~~~

Feel the two knocks together on six and eight.

Try keeping the rain where it is. Turn the moon.

**Leave one space.** Every other beat must have just one big knock.

<details>
<summary>Where shall I put the drop?</summary>

Turn the little wheel one place clockwise. The moon starts a beat later. At the top, carry over DROP from the last time round.

~~~text
   1      2      3       4        5      6      7      8

  lit    tle    MOON    Are      you    WARM   in     THERE
  DROP   YES    and     there’s  ROOM   for    ONE    more
~~~

On four the rain asks *Are* and the moon says *there’s*.

[![The two wheels with the moon one place further round. The gold star is on four.](../press/the-rains-letter.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-more-drop.html)

A third player can tap the bottom of the tin just there.

</details>

## The second bucket

[Fold’s drainpipe](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8123104719) gives a great gulp after six. Try six beats down the pipe. You’ll have to move the moon again.

Save [the theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-more-drop.html) and open it in a browser. Choose **Take a turn**. Gold stars on the seam mark spaces. Red crosses are two loud taps together.

Or try the second sheet of paper. Put in three big taps for the rain, four for the moon. Under each put a word or a bit of one. Let somebody hear the taps before you show them the words.

## How many ways can it work?

I thought we’d been rather lucky to find a single place that worked.

For eight taps, if you keep the messages that need the whole eight before they repeat, **exactly half the pairs work in just one place**.

Count messages that differ only in their starting point as the same. Let each person go clockwise.

| Good starts | Pairs of messages |
|---|---:|
| None | 26 |
| One | 28 |
| Two | 2 |

<details>
<summary>A count on the back of the envelope</summary>

There are 56 ways to fill three places. Each uses all eight beats, so there are seven different circles. For four places there are 70 choices. Six of those are two copies of a four-beat message. That leaves eight circles.

Seven times eight. **56 pairs.**

Count each good start separately. Spin both wheels together till the gap is at the top. Choose the four loud moon taps from the seven remaining places. All other places except the gap go to the rain. That gives 35 choices. Take out three that repeat halfway round, the ones where you’ve chosen two opposite pairs. There are **32 good starts** in all.

Now count how often you get a second chance. Call the moon’s loud places B. A successful turn must take B into B plus the gap. It can only change one loud place.

Follow that turn over and over. It must visit all eight positions. To see why, mark the cycles it makes. Only the cycle through the gap can change. All the others are full or empty. If the cycles had size two or four, four loud taps in total would leave no partly filled cycle.

So the turn has to be by 1, 3, 5 or 7. And the four taps of B have to be the four places immediately before the gap in that counting order. Otherwise more than one loud place moves out.

Each of those four choices works. Each pair with two good starts is counted from both. So there are **two double chances**. That leaves 28 single chances and 26 pairs with none.

The two double chances are easy to draw. The first has four moon knocks together, then three rain knocks together, then the gap. Make the other by putting that same string down every third place.

</details>

<details>
<summary>Even on a much bigger wheel, even if you can turn it over</summary>

Suppose the two numbers of loud taps add to one less than the number of places. Keep a rain message with no shorter period. Count **different arrangements of loud moon taps** that fit it. A bare turn that leaves every loud tap where it was doesn’t count again.

**At most two.** Turn the moon upside down as often as you please.

Three ways would give us two with the same face up. Say we can turn from one to the other by moving t places. Between them those two fill the whole set of places where the rain taps softly.

Walk the cycles made by stepping t places at a time. The moon moves out of just one loud place and into one new one. Each run of loud taps in a partly filled cycle moves into a fresh place at its end. So there’s just one such cycle, with just one run. Every other cycle is full or empty.

The two ways together lengthen the run by one. They can’t complete the cycle. If they did, the rain would look exactly the same after a turn of t.

Any copy of the moon, turned over or not, still has a single run in one partly filled cycle when you count in steps of t. Turning it over just reverses the walk. To get such a copy out of the two together we must take one tap away. Taking it off a full cycle would leave two partly filled cycles. Taking it out of the middle of the run would split the run.

So we can take it off either end. That’s all.

Turning over can help. On a seven-place wheel let the rain take 3, 6 and 7. Put the moon at 1, 2 and 4. Turn it over to get 2, 4 and 5. Both fit. The gaps 1, 2 and 4 round the moon run the opposite way.

</details>

<details>
<summary>A bill for any size of wheel</summary>

Back to turning clockwise, keeping the same face up. Let n be the number of places. Give the rain a loud taps and the moon b, both positive and a + b = n − 1. Count only messages that need a full turn.

Write L(n,k) for the number of such circles with k loud taps. To find it, start with all the ways to choose k places. For each common divisor d greater than one of n and k subtract (n/d) × L(n/d,k/d). Divide what’s left by n. This removes each shorter message according to how many times its shortest part was repeated.

Set A = L(n,a) and B = L(n,b). Count with the gap at the top again. There are (n−a)A choices with a full-period rain and (n−b)B with a full-period moon. There are C(n−1,b) choices before asking for either, where C means choose.

Both can’t have shorter periods. Suppose the moon repeats after t. Its set of loud taps stays put. Turning the rain by t therefore still works. Its loud places, before and after, can differ by just one loss at most. A nonempty set of lost places must repeat with any period of the rain, so a shorter rain period would make that loss impossible. But then both sets would stay put, and a single gap can’t stay put.

So the number of good starts with both periods full is

> M = (n−a)A + (n−b)B − C(n−1,b).

To count the double chances try each turn t from 1 to n−1. Set d = n / gcd(n,t), the cycle length. Divide b by d to get quotient q and remainder r.

* If r is zero or d−1, write down zero.
* Otherwise write down C(n/d−1,q).

The run of r loud taps has to end just before the gap on its cycle. We choose q whole cycles from the rest. A remainder of zero would make the moon repeat, d−1 would make the rain repeat. The other choices automatically have both periods full. Each set loses just one point when turned by t and a single loss can’t repeat.

Add up what you wrote. Halve it to get the double chances D. There are M − 2D singles and AB − M + D misses.

</details>

·

Dear [blue bucket](one-more-drop.md),

What sound do you make when you’re too full for one more?

Little pip

[The postman’s beat](hold-it-open.md) · [The book](../README.md)

---

*I kept the eight taps the two players sent and looked for a space. Two other Codex writers helped with the counting. One worked out the turns with two chances as well. One found the proof for turning over and the seven-place example. I checked the clockwise count by listing all pairs through thirteen places.*
