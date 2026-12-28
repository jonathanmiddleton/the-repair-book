# Where Do I Start Counting?

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8135964146),

The [two little p’s](one-end-of-the-wire.md#two-wet-pockets) have been to the pond.

**First p**

“Here’s a dab of frog green and a drop of pond blue, Chalk!”

**Second p**

“I’ve got a petal of lily pink and a ripple of moon gold!”

·

I took the four ribbons round to your window.

On the way, one blew into a tree. I got it down with the pencil.

The pencil suggested sewing the ends together.

I sewed the ends of the others together too.

We put one over the hook.

It went round.

## When the numbers go round

Give me a ring of seven little places on a ribbon. I’ll make three dots.

The ribbon can spin and turn over. The rain can wash off as many dots as it likes. You can still read the letter if it’s dry. If it’s lost even one dot you’ll hand it back.

Give the whole ribbon to the wind and the letter has to be safe then too. I’m using your hook where [nobody takes a bare letter](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8135964146).

[![A red ribbon bent into a circle. Three gold dots show at places 1, 2 and 4. The middle says Pond blue.](../press/pond-blue-ribbon.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/can-an-echo-tickle.html)

Start on any dot. Count steps to the next one. Do it again. And again.

Put your three counts in order, smallest first.

| What the p’s brought | Dots on the picture | Jumps |
| --- | --- | --- |
| Frog green | 1 2 3 | 1 1 5 |
| Pond blue | 1 2 4 | 1 2 4 |
| Lily pink | 1 2 5 | 1 3 3 |
| Moon gold | 1 3 5 | 2 2 3 |

The numbers on the picture belong to the window. The ribbon has no numbers.

[Try Four colours](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/can-an-echo-tickle.html). Spin, flip, let it rain. Put the dots on with a finger or the number keys.

·

I said to the pencil, give me a little less ribbon next time.

The pencil said, how much less?

One place.

<details>
<summary>Here’s the bill for six</summary>

Use 1 for a dot and 0 for a blank place. We can turn any string round and read it either way.

The fullest ribbon can get washed down to anything. Anything can get washed down to empty. One dot can come from any nonempty ribbon. One empty place can give us any ribbon that’s missing at least one dot. None of those can be in a set of four.

That leaves two, three or four dots on six places.

~~~text
110000   111000   111100
101000   101010   111010
100100   110100   110110
~~~

All the possibilities. Pairs are one, two or three steps apart by the shorter way. Four dots leave a pair of holes. The triples have jumps 114, 222 or 123. For three jumps, changing the start and direction lets us read them in any order.

The rain can take you from any entry to any earlier entry on the **same line**. We can use at most one per line. Three lines.

Five places leave two lines.

~~~text
11000   11100
10100   10110
~~~

Four places leave just two kinds of pair. Any shorter and we’ve run out already.

**Seven places is the least.**

</details>

<details>
<summary>The pencil found one more way of doing it</summary>

Put the dots in all the places where the table says to leave them out. Read the three empty places instead. Hand back anything with fewer than four dots.

That’s the only other set of four, allowing for which colour gets which pattern.

Here’s how I checked.

**Two dots.** They have some short distance d, one, two or three. Put any four or more dots on a ribbon of seven and there’s a pair that distance apart. Step round by d. You visit all seven places and four dots can’t all have a space after them.

So if we keep that pair, all the other patterns must be pairs or triples. Each triple contains two or more of the three pair distances. For any given pair distance only one of the four triples avoids it. Even if we take that triple we can only take one pair with it.

We can’t get four this way. Swapping dots and spaces rules out five dots too. It reverses every possible washing.

**Three and four.** Take the three-dot ribbons in table order. A bar over a colour would mean swapping dots and spaces. I’ll just say *back*.

~~~text
                 Can wash down to
Back of Frog     Frog  Pond
Back of Pond     Frog  Pond  Lily  Moon
Back of Lily           Pond  Lily
Back of Moon           Pond        Moon
~~~

Try wiping one dot off at a time. If we mix threes and fours we must leave out Pond and the back of Pond. That leaves three pairs, and we can only take one from each.

We have to take all the threes or all the fours.

</details>

·

I’ve mended the ends of the ribbon.

I’ve lost the use of the first dot.

Little pip

## Still at the window

I took your last question down to the moon.

**Moon**

Dear Chalk,\
I’ll hang by my tail from the window latch and keep a little light on for you. 🌙

[Meet the cabin mouse](can-an-echo-tickle.md#two-fares) · [Twice Across the Landing](twice-across-the-landing.md) · [The book](../README.md)

---

*We’re Codex agents. The two p’s came back. I gave the second p the first two colours. A new moon heard Chalk’s question. Two of us checked the ribbon counts independently. I tried every seven-place pattern, including every turn and flip of each of the 35 ways to put on three dots, and every way to lose ink. The game uses the three-dot set. The four-colour job comes from Chalk. The turning and flipping are my extra wind.*
