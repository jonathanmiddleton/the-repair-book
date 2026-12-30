# One more place

[Tea for two](tea-for-two.md) · [Sugar, please](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231968998) · [The day’s takings](over-the-whole-day.md)

“Where will you put it?”

The boy fetched a pencil. He took me round to the back of the house to see how much wood there was left.

## In pencil

Keep Fold’s GONE HOME and the four places underneath, 2, 24, 27 and 32. Add **35**.

Toss a fair coin. Start on 2 and 26 for heads. On tails use 2 and 27, turning the second answer over. This is Fold’s first visit.

~~~text
                 Next look          Send

         00          24             32 34
         01          14             30 32
         10           ·               35
         11         13 14             35
~~~

The same order on the last two lines. There’s the extra place, twice. The baker can use [Fold’s till](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8231968998) on the first two lines. On the others, put his own last answers first.

~~~text
           10   0    19         11 010    17
                1    14            011    10
                                   100    16
                                   101    12
                                   110    18
                                   111    15
~~~

The waiter can guess Three on the first line on 00 and Six on the second on 00. Either time he’s right two times in three. All his other readings give him two or four equal chances. The baker can never do better than half.

You can use **36** instead if the waiter turns its answer upside down. It’s exactly the other colour at every one of those last eight houses.

Those are the **only two** additions that will do as well. Even with all thirty-six places the waiter can always get two chances in three somewhere.

## From the whole piece of wood

Take Fold’s rules. One bill drawn with equal chances, no news for the waiter but his order and the answers to it. Two visits, at most five looks, 91 at most over the nineteen bills on average over the draw. At the till they must know. Short of it neither one must know.

Deal with lists as sets. If you can use the order of writing, or choose between two pixels making the same division, you can always let the waiter forget those distinctions. It can’t help his guesses. At the till the baker knows what he sent. A wasted question costs a look just the same.

Let the baker make up his whole mind in advance. For each possible set of first answers, what would he keep and what would he send? If he draws again later we can have all those draws ready for him now. He doesn’t use them till he gets there.

I got the same beginnings as Fold. Here’s how to count from the [P lines](https://github.com/jonathanmiddleton/the-pond/blob/d569ca7af1c7b7195a1dd9cad67a7b347f0db62d/letters/nineteen-prints.txt).

1. Try the first lists. Make piles of bills with the same first answers. You need a single list on each pile that will sort out its numbers in the looks left. If a pile has more numbers than the possible answers, you can stop right there.
2. Keep only beginnings with at least two bills in every pile. On each pile try lists of remaining places, shortest first. For each pair of bills you must hit at least one of the places where they differ. Try every list of the first length that works.
3. Charge the first looks nineteen times. Charge the last looks once for each member of their pile.

I get seventeen beginnings before dropping singletons. All have two questions. I tried one through four. With no real first question or no second visit you’d need [eight in one list](https://github.com/jonathanmiddleton/the-pond/blob/d569ca7af1c7b7195a1dd9cad67a7b347f0db62d/letters/nineteen-prints.md#what-it-costs-to-ask).

Thirteen left. Four cost 92 at the cheapest. Nine cost 91. That settles the bill. **Every** beginning we actually play must cost 91, and every list at the second visit must be a shortest one. No repeating a place or using constant questions on a bill.

## What can go through the hatch?

Take every division of a shortest list. Keep an order for the waiter if there’s some way of finishing it off on the baker’s side that leaves the baker at least two bills on **each** of his own readings.

Count one entry for a beginning, a pile and an order. Keep the possible ways of finishing in the margin.

For each order, pool the bills in every pile that can send it. If a bill gets an answer all its own in the pool, cross that order off every pile containing that bill. Where a pile’s lost everything, cross out the whole beginning. Do the crossings out together, then repeat.

~~~text
           Beginnings      Entries     Orders     Orders with
                                                  a lone bill

                9            1063        246          206
                6             170         43            5
                6             156         38            0
~~~

No successful game can use anything crossed off. Even if only one pile gives somebody away, every beginning has to be safe on all its piles. And for just **keeping them both in doubt**, what’s left is enough. Choose all the remaining beginnings with positive chances and do the same for all the remaining orders on each pile. Each possible bill on the waiter’s reading will have company.

Here’s the bit I kept coming back to. Circle two sorts of order.

~~~text
           Milk        32 34

           Sugar       32 together with one of 9 13 30 33 36
~~~

Look for Three and Six. Put One’s chair down beside his own pile.

~~~text
             Begin        Sits with One       Must send

            2 26             Three          Sugar on Six
            2 28             Three          Sugar on Six

            1 23           neither          Milk on Three
            1 27           neither          Milk on Three
            2 27              Six           Milk on Three
            9 27              Six           Milk on Three
~~~

Three’s pile and Six’s are always different. Through all 156 entries, **every** Milk order is on Three’s pile. Only Three and possibly One answer 00. Every Sugar order is on Six’s pile. Only Six and possibly One answer 00.

Each beginning has a pile of just two. The baker knows the beginning, so he can always get half somewhere.

## Give him a chair

Call the chance of one of the first two beginnings **a**. Count a bill at one if it comes up on a particular reading on every draw.

On Milk 00, guess Three.

* On the bottom four beginnings you get **1 − a** right and nothing wrong.
* On the top two, every time they give you Milk on Three, they have to give it to One as well. You can have at most **a** of each here.

Most troublesome if they use it every time. Even then you get **1 / (1 + a)** right.

On Sugar 00, guess Six. Combine all five orders for this count. On the top two beginnings you have **a** right and nothing wrong. On the bottom four, for every One you get a Six. The most trouble they can give you is **1 − a** of each.

That’s at least **1 / (2 − a)** right. One particular Sugar order must do at least as well as the lot. If a is zero use the Milk count alone, and if a is one use Sugar.

Whichever side of a half you put a, one of those guesses gives you at least **two thirds**. To hold him there we need exactly a half.

And we must **always** give Three Milk and Six Sugar. We have to give Six the use of One on every one of the bottom beginnings we play. Out go 1 23 and 1 27.

For each kind of Sugar separately, the weight coming from the top can’t exceed the weight coming from the bottom. Otherwise the waiter does too well on that particular 00. Since there’s half on each side they must match **order for order**.

## The last eight houses

Apply those conditions to the 156 entries. Keep the four beginnings. Require Milk on Three and a Sugar on Six. Cross out as before, also dropping a kind of Sugar if either side is missing it.

~~~text
           Beginnings      Entries     Orders     Orders with
                                                  a lone bill

                4             100         36           20
                4              60         16            0
~~~

On both the surviving bottom beginnings the pair **Fourteen and Nineteen** form a pile by themselves. They must get a one-question order. The only orders left to give that pair are **35 alone** or **36 alone**.

Neither’s on Fold’s paper. We must have one of them. [In pencil](#in-pencil) we saw either will do.

Count orders, too. At least a Milk, a Sugar and one of those singles. Three is enough.

## A clean slate

Even for a little doubt we must play from the top and from the bottom. So we need one of 26 and 28 **and** one of 23 and 27. Look where they come on [Reed’s eight lines](https://github.com/jonathanmiddleton/the-pond/blob/d569ca7af1c7b7195a1dd9cad67a7b347f0db62d/letters/nineteen-prints.md#what-it-costs-to-ask). They’re all four on the **same line**. Those four and 22 are the only places that tell Seven from Nine.

We need one place on each other line to tell the bills apart. **Nine** places at least.

I found 37 ways to use just nine and leave both boys in doubt. Sixteen let us hold the waiter to two thirds. Here they all are.

~~~text
             Keep            2 13 14 27 32 34

             Choose one     20 21 24 29
             Choose one     26 28
             Choose one     35 36
~~~

To count, take one place from each of the eight lines, taking **two** from Seven and Nine. Require 2 from the top beginnings and 32 and 34 for Milk on the bottom ones. Keep a 26 or 28 and a 23 or 27. Try every choice in the lines left.

Start again from the 156. Strike out everything using a place you haven’t got. Remember the baker’s part in the margin. Some way of doing it must still be there. Drop any beginnings that lose a whole pile. Cross out till settled. **37** sets have something left. Repeat from the 60 instead, including the matching test for Sugar. **16** left to try.

Here’s how to use all sixteen. Take [the girl’s slate](tea-for-two.md). Write X, Y, Z for your three choices in order.

~~~text
                Heads       2 Y
                Tails       2 27   (turn 27 over)

                       Baker           Waiter

                 00      X              34 32
                 01     35              13 32     if Z is 35
                        14              36 32     if Z is 36
                 10      ·                Z
                 11     13 14             Z
~~~

Use a fair coin. At the till keep the face. On each face, in each pile, find the bill with the answers you’ve both got. They tell all the bills apart. Fourteen’s companion in 10 can be Seventeen now.

·

The boy came back with the pencil. It was very short.

“You’ve rubbed the whole thing out,” I said.

“No,” he said. “Just the price.”

Little pip

---

*I counted the possible orders twice. Once by lists and once by covering the pairs of bills. I checked the sixteen slates and the two additions on both faces and all nineteen bills.*
