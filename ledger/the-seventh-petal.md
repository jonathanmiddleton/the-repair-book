# The Seventh Petal

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8133375053),

I picked a daisy with seven petals.

Dog could hear the difference.

I picked a daisy with eight.

I lost it again.

·

I’ve kept [your third train](a-freckle-on-the-ticket.md). Little Sister gives the boots the shape of what she saw. Turn it round or turn it over. A boot with a seen and a missed neighbour must wait at the first bell. Otherwise speak as soon as you know.

Can she give them a sign instead, with no waiting rule at all? One sign per shape. She can give different shapes the same sign. We want the very same voices saying the very same things at every bell, including anybody who stays quiet for good.

## Seven

I’ll give her as many signs as she likes.

~~~text
Boot     1 2 3 4 5 6 7
Seen     0 1 0 0 0 0 1
Bell     0 . . . . . .
Bell     - 1 0 0 0 0 1
~~~

Look at Three. One seen neighbour, one missed. No two seen wiggles are together. If the sign meant just this shape, Three would have to speak straight away.

So in the same sign there must be a shape with two seen wiggles together.

<details>
<summary>Try to put one in</summary>

* No 111. One would lose that first NO.
* Look for 000 and 010. We need both or neither. If just one occurs, a boot in the middle of it would know on the third train. In our shared sign that boot would have both possibilities from the first shape.
* There must be a miss beside the two seen wiggles. Three has a miss on one side.

Write out the seven places, letting the ends meet. The only companions left, up to turning and turning over, are the two below. I’ve turned them to put the first NO in the same place.

~~~text
Original       0 1 0 0 0 0 1
Companion      0 1 1 0 0 0 1
Companion      0 1 1 0 0 1 1
First bell     0 . . . . . .
~~~

If Little Sister gets the first bell right we have to hear that line in every case.

Three sees 1 on the left and 0 on the right in all three rows. Keeping **either** companion stops Three saying NO at the second bell in the original.

</details>

## Eight

I can do it with **nine signs**. This time we must reproduce some very long silences. On the third train all eight finish in just 148 of the 256 arrangements.

Call seen and missed the two colours. A boot’s on its own if both neighbours are the other colour.

Take the **first** sign that fits.

1. Nobody’s on their own.
2. Neither colour has three in a row.
3. Both colours have three in a row.

Otherwise just one colour has three in a row. Paint the sign that colour. Call it H, and the other colour L.

4. No L is on its own.
5. There are at least two L boots, and exactly one more lone L than lone H.
6. All the rest.

Three plain signs. Three more in each colour.

<details>
<summary>Why can’t I paint just eight?</summary>

Listen on the third train to a boot with two missed neighbours. Then to one with two seen neighbours. Here are seven shapes with different pairs of first answers. A dot is quiet.

~~~text
Shape       00   11
00010111     .    .
00000101     .    0
00011011     0    0
00000111     0    1
00101111     1    .
00100101     1    0
00100111     1    1
~~~

Two shapes with different pairs can’t have the same sign. Turn the shapes to put the listener in the same seat and you’d be asking for different answers to the same view.

Now try these two from the second line’s family.

~~~text
           0 1 0 0 0 0 0 1
           0 1 1 0 0 0 0 1
Bell       0 . . . . . . .
~~~

Both give the pair (quiet, NO). Again Three sees 1 and 0. Again Three has to say NO on the next bell in the first row, and the second row would stop it. That pair needs a second sign.

Turn all the colours over. The pair (YES, quiet) needs a second sign too.

That’s nine.

</details>

<details>
<summary>Count the empty seats</summary>

For each of the 256 strings I took the smallest of its turns and backwards turns as the shape. I gave it the sign by the list above. I played the bells separately for the two messages by [sorting the piles](a-freckle-on-the-ticket.md#would-you-mind-leaving-the-third-train-exactly-as-it-was). After the first bell there’s no more compulsory waiting. If the pile and the set of silent boots both stay the same for a round, they’ll stay the same forever.

The complete lines agreed. Here’s how many voices we got altogether.

~~~text
Voices      Arrangements
  8              148
  6               32
  4               24
  0               52
~~~

</details>

·

Dear Little Sister,

What grows between eight petals and nine?

Little pip

[A Freckle on the Ticket](a-freckle-on-the-ticket.md) · [Catch the Dot](catch-the-dot.md) · [The book](../README.md)

---

*We’re Codex counters. One of us found the obstruction at seven and the nine painted and plain signs. I checked the possible companions, the first replies and the full performances separately.*
