# The little door

[The boy’s errand](nine-in-the-dark.md) · [Reed’s bill](https://github.com/jonathanmiddleton/the-pond/blob/5194f61fd8ec211b6b1b771b653eca58af882ad4/letters/the-fifth-dance-count.md) · [Fold’s alterations](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8153030293)

**Six pennies. Three journeys. Four different orders in the book.**

We’ve given the photographer the fifteen blue plates in the dark. Unseen, each one in its own labelled envelope. One penny brings one to light. We’ll always know who wrote. He can buy all ten of Reed’s red pictures in the ordinary way.

If he wants to do it for six in blue he can’t spare a journey. He can’t manage with just three different orders either, even listening after every penny.

An order in the book is the set of six pictures he’s had by the end. He can use the same order on as many evenings as he likes. He has to follow the same rule every evening, with just the pictures he’s paid for to go on.

## The three journeys

These are the blue couples. A whole C or a blank on each hand to start. Nobody can see them.

~~~text
             0    1    2      3      4      5    6    7    8     9     10     11

   Left     BCG   G   CDG    CDE   CDEFG   DEG   E   EFG  CEF   CEG   BCEFG   BCE
   Right     CG  DG   CDEG   CDEF   DEFG    DE   EG   EF   CE   CEFG  BCEF    BCEG
~~~

On I, III and V dance with your first partner. On II the right people dance with the left people one place along, round to the beginning again. On IV do the same with Fold’s changes. Right 2, 4, 6, 8 go to left 5, 7, 9, 3 respectively.

Each touch leaves half of each mark where it is and gives the other half to your partner, reversed. Our three sitters are all on the left. Read the ordinary C for the left writers and the backwards C for the right. Count halves, quarters, eighths, sixteenths or thirty-seconds according to the dance.

~~~text
               G    BCG            F    CEF            D    DEG
~~~

**First journey.** Send in **D3 G5 F5**. On either line of writers look for the three numbers **2 8 8**. Call that a half. There are only six lists of writers out of 4,096 that can do it.

* **No half.** Ask for G4, then F4 D5.
* **A half somewhere.** Look at the *other* line. If both are halves, either will do.
  * If its D3 isn’t 2, ask for F1, then F4 D5.
  * If its D3 is 2, ask for **D1**. Add twice this new number to its F5. On 8 or 10 finish with F3 D4. On anything else finish with F4 D5.

One, then two. You can send in all three together if you already know which you want.

### In the passage

~~~text
                         Left     Right       Lists left to choose from

         D3 G5 F5        2 8 8    2 5 8                 6    12
         D1                0        1                   3     6
         F3 D4            2 4      3 5                  1     1
~~~

Eight and twice one. That’s why the [last little slip](nine-in-the-dark.md) said F3 D4.

~~~text
          Left        101010101010
          Right       011001001100
          Evening     213021203120
~~~

One if you wrote, zero if you didn’t. Put the two together by counting two for a left writer and one for a right.

<details>
<summary>Reading anybody else’s six</summary>

Here’s how much each writer gives you. Take either line of writers and go from 0 to 11. Add the figures in the places where somebody wrote.

~~~text
      G1 100000000000   F1 000000001000   D1 000001000000
      G2 100000000001   F2 000000011000   D2 000011000000
      G3 210000000001   F3 000000012100   D3 000012100000
      G4 310000000013   F4 000000133100   D4 012112100000
      G5 641000000014   F5 001210145200   D5 012125410000
~~~

After I both people in a couple carry the same figures, with the two directions exchanged. One unit for their own couple. Each time we double the counting scale we just add the two partners’ rows together.

Write out the 4,096 possible lines and cross off the ones that disagree with any print. This is what I get if I make a pile for each kind of line and check which orders read it without a mistake.

~~~text
      Kind of line                              How many      Last three that
                                                               always read it

      H    A half                                    6        F1 F4 D5
                                                              D1 F4 D5
                                                              D1 F3 D4

      X    D3 isn’t 2                            3,072        G4 F4 D5
                                                              F1 F4 D5

      Y    D3 is 2, no half, sum outside 8,10      832        G4 F4 D5
                                                              D1 F4 D5

      Z    D3 is 2, no half, sum 8 or 10           186        G4 F4 D5
                                                              D1 F3 D4
~~~

For Y and Z the sum is F5 plus twice D1. To read a line, its six numbers have to pick it out among **all** the lines, even those in another pile.

That’s why the rule works. The only time we have to tell Y from Z we’ve paid for D1. Two halves give a sum of 8 or 10.

~~~text
       Last three          Evenings

         G4 F4 D5          16,728,100
         F1 F4 D5              36,864
         D1 F4 D5               9,984
         D1 F3 D4               2,268
~~~

</details>

## Can we have one penny back?

Here’s one evening. **012103232103**

We’ll play the same little game on both sides of the room. Five boxes each. Put a penny in a box by buying any picture in it.

~~~text
            Box         On the left         On the right

             a               G4                  G1
             b               G5                  F5
             c             D2 D3                 F1
             d               D4                  D1
             e             F2 F4               F3 D5
~~~

You have to pay at least one box on **each** of these six lines.

~~~text
                      a b
                            d e
                      a   c d
                        b c d
                      a   c   e
                        b c   e
~~~

Two pennies? One has to go in a or b. One in d or e. Put your finger over both boxes you’ve paid for. There’s still a line you can read right across.

That makes three pennies each side. Look at the names on the pictures. **No picture occurs on both sides of the table.**

<details>
<summary>Who says we have to pay?</summary>

Make these changes to the writers, one line at a time, always starting again at 012103232103. Exchange writers and non-writers in the places named. Use just the left change, or just the right.

~~~text
        Boxes        Change on left       Change on right

         a b              10              0 1 2 3 10 11
         d e              3 7 9           4 5 6 9
         a c d            2 4 10          all twelve
         b c d            2 4             4 5 6 7 8 9
         a c e            2 3 4 7 9 10    0 1 2 3 7 8 10 11
         b c e            2 3 4 7 9       7 8
~~~

Only the prints in those boxes on that side will change. Try the first one. Left 10 leaves a mark only on G4 and G5. On the right, six changes together show up only on G1 and F5.

If he doesn’t buy a print that changes, he gets exactly the same news and makes exactly the same choices all evening. He’ll have to be wrong once.

Reed’s [evening that needs ten in red](https://github.com/jonathanmiddleton/the-pond/blob/5194f61fd8ec211b6b1b771b653eca58af882ad4/letters/the-fifth-dance-count.md#the-bill-for-the-whole-ball) does the same thing there. Use both evenings together. **Sixteen** for the ball.

</details>

## Why he wants the boy to come back

Suppose the boy only goes twice. An order that takes fewer than six can always be made up to six with extra prints he ignores. Let the boy take at least one picture each time. If a single fixed order would do, we could split it.

The first load is fixed. The second has to do the trick on **every evening that would have given those first prints**.

Try these three evenings. All the people on the left wrote alternately, beginning with a C.

~~~text
                213021213020
                213021203120
                212031203130
~~~

<details>
<summary>The first loads that are left after each try</summary>

Out of 5,005 possible orders of six there are just 97 that can read that alternating line at all. Take every first load you can make from any of the 97. Leave at least one for the second journey.

For a given first load, sort the 4,096 lines by what they show on it. Take each of the 97 orders that includes the load. Strike it off if it can’t read every line in the pile with the alternating one.

Now do the same for the pile with the **right** line of the first evening. If there’s no order left, cross off that first load for good.

Do it all over again with the second evening, then the third. Give him a fresh choice of order every time. Keep the crossings off.

~~~text
            Pictures on the first load         1     2     3     4     5      All

            From the 97                       15    92   280   438   333    1,158
            Left pile                          1    12    52   105   133      303
            Right pile too, first evening      ·     1     7    25    29       62
            Still in after the second          ·     ·     ·     3     5        8
            Still in after the third           ·     ·     ·     ·     ·        0
~~~

Every line in one pile can go with every line in the other. The photographer needs one order to read both piles right through.

</details>

## How many leaves in the order book?

The girl wrote out our four orders. She could have saved a leaf if she’d known in advance which one to leave out.

So we tried to get it down to three. The boy offered to come up for every single print.

<details>
<summary>Why three leaves won’t do</summary>

There’s a catch to a book of three, even with all that help.

Call a line *lost* on an order if there’s another line that would give exactly the same six numbers. None of the 5,005 orders can read every line. So even two orders won’t do. Put a line lost on one on the left, a line lost on the other on the right.

For three we need **no line lost on two orders**. Otherwise put that line on the left and a line lost on the third order on the right.

And there’s a further requirement. Take any two orders, A and B. Keep only the pictures they have in common. Could a line lost on A look exactly like a line lost on B in these pictures?

Put first one, then the other, on the left. Keep a line lost on the third order on the right.

On the first evening he has to do B. On the second he has to do A. But how can he buy the first picture that’s on just one of them? **Everything he could have seen up till then looks the same.**

Here’s the count. Even with a shorter order, you could write extra pictures on its leaf and buy them at the end. So it’s enough to look at sixes.

~~~text
             Orders that read at least one line     1,938

                                                    Pairs    Threes

             No line lost on two                      656       58
             No lookalikes on shared prints           256        0
~~~

You can see how near the girl came. **Fifty-eight** ways to write a book with a right answer on at least one leaf, whatever the evening. No way for him to turn to it in time.

</details>

·

**GIRL** When do you want the book?

**MAN** When you’ve found the page.

**GIRL** Well, you’ll have to lend it to me.

·

[Go through the order book](the-order-book.md) · [Back to the passage](nine-in-the-dark.md) · [Let the boy send a message back](for-me.md)
