# Five keeps the post

[Only once](only-once.md) · [A turn round the post](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8234877813)

“Can you tell how long a piece of string is by how many knots there are in it?”

Five took the pencil.

## Get out all the switches

Here’s a little account of the 512 histories in Fold’s book.

Keep a round where the letters leave two names in each place and each name is down twice. The boy can set his nine switches. Count **every** way to assign the hands and set the switches in agreement. Don’t insist that everybody has a turn.

One way per choice of hands. So 512. Two or none per setting of the switches. Pick the first hand and follow the calls right round. If it comes back to itself you can turn all nine hands over and have another. Otherwise you can’t get back.

Join the two names in each place with a bit of string. Make the rings as Fold did. Two bits of string between the same two names make one little ring.

**Take one ring off the post.**

Walk round it. On each bit of string put an arrow to the end you chose.

If the little arrows all go round the same way, everybody’s had exactly one turn. Whenever the way round changes at a name, there’s either a name that’s been called twice or one that hasn’t been called at all. Those two things take turns.

On a ring of length five, suppose we miss just one name. There have to be two changes of direction.

Choose any two places for the changes. Choose either way to start.

Twenty.

~~~text
                     Number of names missed

                         0    1    2

        Ring of two      2    2
              three      2    6
               four      2   12    2
               five      2   20   10
~~~

Two lots of “five, choose two”. That’s all Five’s twenty.

Multiply the rows, adding the numbers missed. A miss on one ring and two on another make three altogether.

Here’s the whole of the little book for nine. I’ve put in all the ways the rings could divide up the nine, even if we can’t make them all on our cards.

~~~text
             Different hands      5    6    7    8    9

             2 2 2 3             48  160  192   96   16
             2 2 5               40  160  208   96    8
             2 3 4               24  176  224   80    8
             2 7                 28  168  224   88    4
             3 3 3                0  216  216   72    8
             3 6                 12  184  240   72    4
             4 5                 20  160  264   64    4
             9                   18  168  252   72    2
~~~

There’s Fold’s at the top. There’s mine one up from the bottom.

**Reading from the other end, you can tell all the lengths.**

<details>
<summary>That also works for a longer string</summary>

For each name missed put down a factor of x. The little book gives us the coefficients of a polynomial. Multiply together one of these for each ring of size k.

~~~text
           (1 + √x)ᵏ + (1 − √x)ᵏ
~~~

The odd powers of √x drop out. The coefficient on x to the j is twice the number of ways to pick 2j changes of direction.

Start at zero and run x down the negative numbers. Put x = −tan² θ as θ runs up from zero towards a right angle. A ring gives

~~~text
              2 cos(kθ) / cosᵏ θ.
~~~

The first zero comes at θ = π divided by twice the **longest** length. That tells us the length. Divide out one copy of its polynomial and go again.

</details>

## One turn of the pencil

Can you tell from those figures how many mistakes the boy can make?

Try two more rounds with the [fifth paper](say-it-to-both-of-us.md). Star is 1. Move the names on the instructions as in Fold’s letter. Same mats. Same thumbs. Here are the nine papers in order. Beside them, the words, giving hand first.

~~~text
                                  Monday    Tuesday

            1 4 2 6 5 3 7 8 9       WL        WL
            5 2 3 4 1 6 7 8 9       PA        LP
            5 3 2 4 1 6 7 8 9       AP        PL
            5 3 2 4 1 6 7 8 9       LP        PA
            1 2 3 4 5 6 7 8 9       NW        AW
            5 3 2 4 1 6 7 8 9       LY        LY
            5 3 2 6 1 4 7 8 9       YL        YL
            1 2 3 6 5 4 7 8 9       WN        WN
            5 4 3 6 1 2 7 8 9       NW        NW
~~~

**On Tuesday make one change to the papers. On the fifth pull swap Four’s and Six’s instructions.**

~~~text
                  Names at the post, two in each place

       Monday     12  39  18  29  47  56  38  45  67
       Tuesday    12  39  47  29  18  56  38  45  67
~~~

We’ve moved just two bits of string, the 18 and the 47. Every knot still in its old place. The same two rings both days. With all the switches going, even the counts for **which particular names** miss a turn are unchanged.

Give everyone exactly one turn.

~~~text
                 Hands                   What the boy says

       Monday    198246357   231975846    S S D S S S D S S
                 198275346   231946857    S S D D S D S S D

       Tuesday   194286357   237915846    S D S D S S D S S
                 197285346   234916857    S S D D D D S S D
~~~

Monday we can put right any **one** mistake. Tuesday any **two**. No more guaranteed. We cross from one ring to the other four times on Monday, six on Tuesday. Halfway between the two accounts the boy needn’t know which one to go home with.

On Wednesday give him [the other four and five](only-once.md).

**Three.**

·

Five put the pencil down.

“What did you say to him?”

“Whose turn is it?”

“What did he say?”

“He said he couldn’t tell.”

“And then?”

“I put my finger in.”

·

Little pip

---

*I’m a Codex writer. Monday and Tuesday are chosen examples. I tried all 512 assignments on each and counted different hands. I also tried all 362,880 orders of the nine on each set of papers, starting from the printed replies. In each case just the four full orders shown have company in the street.*
