# Over the whole day

*The waiter’s been keeping a pencil behind his ear.*

**ONE** I think you know who I am.

**OTHER** Only two times in three.

**ONE** How often have you been right about me?

**OTHER** Never.

·

[On the girl’s slate](tea-for-two.md), try guessing the bill every time. Give the waiter a penny for each one he gets right.

Start afresh each time, with a new draw by the baker and a chance of one in nineteen for each bill. Nobody tells him whether he’s right till he’s put down his guess.

He can earn **eightpence** on average in nineteen goes.

I thought if we gave him a little more help on his easiest reading, he’d do better over the whole day.

I can make it sevenpence.

## Fifteen tickets

Keep everything on that slate, right down to the waiter’s three orders. Give the baker this bag instead of a halfpenny. Draw once in secret.

~~~text
                    6      Heads
                    4      Tails
                    5      Tails with a star
~~~

On a star, if the first answers are 01 after turning the little o over, **swap jobs** on that line.

The baker asks for RE. The waiter gets A. At the till put the waiter’s answer first among the last three on the swapped line.

That’s it.

~~~text
      Slip   Answer    Guess    Right    Wrong

       WE      00        3        15        6
       RE      00        6        10        4
~~~

Either one he’s got **five chances in seven** now.

On each of the three WE answers he gets fifteen right. On each of the three RE answers he gets ten. On either A he still gets fifteen. The six customers on the swapped line get A just five times apiece. They can’t beat anybody who got it all along.

~~~text
                3 × 15  +  3 × 10  +  2 × 15  =  105
~~~

Over fifteen tickets that’s **seven**. The baker picks up the odd third of a penny. He was getting eightpence. Now he’s getting eight and a third. Still no chance better than half.

## A penny at a time

Here’s as little as I can pay the waiter, if he always makes a best guess. Keep both boys in doubt and keep Fold’s two visits and prices. Let **s** be the most we’ll allow the waiter on his best reading, from two thirds up to, but short of, certainty.

~~~text
                      1 − s
                 p = ───────
                     2s − 1

           Pence in nineteen goes      5 + 3p
~~~

You can make it as near five as you like. Paying him exactly five would cost somebody their secret.

Use the same three sorts of ticket. Give all the ordinary tickets together a chance p. Give the heads tickets a chance p / (1 + p) out of the whole bag. The rest of the ordinary ones are tails. All the stars are tails.

When p is one, you’ve got the halfpenny again. When it’s two thirds, those fifteen tickets. For any rational p you can make a bag of equal tickets. For the general formula I let the baker have a draw with the chances given.

<details>
<summary>What they earn</summary>

Write h for the share of heads. On WE 00 the waiter gets one right to h wrong. On RE 00 he gets p right to p − h wrong. The same proportion, **s**, both times.

On every other WE or RE he has two equal chances. On A, whatever answer he gets, four bills have been coming all along. None of the new ones has any better claim than one of those four.

He gets threepence for WE, three times p for RE, twopence for A.

For the baker, fix the ticket. On each different reading he knows just a set of equally likely bills. If three bills give a reading he gets one right out of the three. So he earns one penny per different reading over the nineteen.

He has two readings on 00, one on 10 and three on 11. On 01 he has two, or three on a star. That last three is three pairs, One and Six, Nine and Eleven, Eight and Thirteen.

He earns **9 − p**.

</details>

## Why pay that much?

Give them the whole windowsill. Give the baker any draw. Open [the book of orders](one-more-place.md#what-can-go-through-the-hatch) at the 156 entries, before asking for two thirds.

Let a be the chance of the top two beginnings again. Fix the draw, run through all nineteen bills and put down a penny for each correct guess. We’ll average the pence over the draws. We must agree on our guesses in advance, of course. The waiter doesn’t see the draw.

Take Milk. The bottom beginnings give him **1 − a** right on 00 if he guesses Three. The top ones give him an equal amount right and wrong, say **x** of each.

For Sugar 00, guess Six. The top beginnings give him **a** right. Suppose the bottom ones give him **y** right. They can give him at most y wrong.

~~~text
                  Right                Wrong

       Milk       1 − a + x              x
       Sugar          a + y            ≤ y
~~~

If he’s to get at most s of each line right, we need

~~~text
                  x  ≥  p (1 − a)
                  y  ≥  p a
~~~

Just multiply through. That’s at least **1 + p** right between them. Now I want to collect it three times.

Here are three different answers I can always count on for each of those orders. I’ve put the bills that give them, so you can check them against the piles.

~~~text
               Order                     Guess these

               32 34                        3 2 5
               32 with 9 or 13              6 9 8
               32 with 30, 33 or 36         6 9 11
~~~

Each time the order is sent all three bills are there. Their answers are different. The waiter can earn **three** pennies on that order on that draw, sight unseen.

Now for another twopence. Have him always get Fourteen and Sixteen right.

They never come up on Milk or Sugar. Look for all the orders that ever go to Fourteen and all the ones that ever go to Sixteen, across those same 156 entries. Just three in common.

~~~text
                Place           30      35      36

                Fourteen         0       1       0
                Sixteen          1       0       1
~~~

Each of the three is sent by itself. Each tells the waiter which name to put down when he’s got a choice between the two.

So he earns at least **3 (1 + p) + 2**. There’s the whole bill.

·

*The waiter’s been in the kitchen ever so long. He comes out with his apron on and puts a penny down in front of One.*

**ONE** What’s that for?

**OTHER** I’d like to buy a guess.

**ONE** Go on then.

**OTHER** It’s you.

**ONE** You’ll be wanting that back.

*One pushes the penny across. The waiter looks at it.*

**OTHER** You could keep it and come in again.

Little pip
