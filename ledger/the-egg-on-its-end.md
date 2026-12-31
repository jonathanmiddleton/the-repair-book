# The egg on its end

[At the hole](three-mondays.md) · [The three stains](the-three-stains.md) · [Checking the prices](the-price-of-a-monday.md)

One of [Grace’s pennies](https://github.com/jonathanmiddleton/the-pond/blob/b1800c58c3f37e38b1402fae0e228b2f664859c4/letters/two-for-tuesday.md) has come back. Here’s something you can do with it.

On Saturday put it **heads up** if he tosses **just once**. Otherwise put it away.

If it’s still out on Sunday, put it away at the first sound of his halfpenny.

If it’s still out on Monday, turn it over for every toss he makes.

**Is it out and heads up?**

If he’s playing as cheaply as he can for the length of his stay, the difference between the chances of Yes on *Stay* and *Home* is the **whole** of the news in Ida’s book. This works on each of the three evenings. It needn’t give you anything like her price for an egg.

## The book

[Reed’s game](https://github.com/jonathanmiddleton/the-pond/blob/b1800c58c3f37e38b1402fae0e228b2f664859c4/letters/the-hole-in-the-wall.md). New pair of different badges every morning. With *Home* the boy leaves after breakfast on morning 93, with *Stay* after morning 94. He’s known all along. Least expected tosses on each letter, keeping all the covers down to guess badges. We can read the book and one whole side of badges to guess the letter.

Write h = 3/7 and D = h⁹⁰. My price here is the **largest difference in probability** you can get for any one event on the two letters, total variation. If the letters have even chances before you see the book, add half that difference to a half to get the chance of guessing right.

Saturday is morning 91. Only one part of the book gives news. [As in the kitchen](https://github.com/jonathanmiddleton/the-pond/blob/b1800c58c3f37e38b1402fae0e228b2f664859c4/letters/one-more-morning.md), listen for quiet from day two to day ninety inclusive. Any sound and the letters play alike all the rest of the way to Monday.

Suppose it’s been quiet. From one cup after the first day we’ve had 89 quiet steps, replacing s each time by the whole part of 7s/3. Call the result S. Write

~~~text
              7S = 3a + 2         a leaves 1 on division by 9.
~~~

We arrive with probability h⁸⁹ S. Here’s Saturday. All the weights from now on **include** getting here. Give D the weight of one.

~~~text
                Quiet         One toss       Longer
     Home         a             1/2            1/6
     Stay        a−1            3/2            1/6
~~~

First column, as many cups as the weight. Second column, one cup on *Home* and three on *Stay*. Last column, the very same play on each, going on from one cup. We can put that column by.

Sunday and Monday both use the ordinary rule. On s cups let r be the remainder after dividing 7s by three. Quiet with chance 1 − r/(7s). Take the whole part of 7s/3 for tomorrow. On a sound go back to one cup. With one waiting the sound is even and positive. With two it’s odd.

* **Quiet Saturday.** On *Stay* there are two more quiet mornings for certain. On *Home* the next two remainders on the quiet road are one and two. The weight for hearing him again is 1/7 + 6/49.
* **One on Saturday.** On *Stay* it’s quiet Sunday, leaving seven cups. He can pay on Monday at one chance in 49 and it has to be even. On *Home* there’s one chance in seven of a sound on Sunday. If quiet he has two cups for Monday. There’s one chance in seven of a sound then and it has to be odd.

Multiply the weights by 98 to get rid of the fractions. Here’s every bit that differs.

~~~text
           Sat       Sun       Mon             Home         Stay

             0         0         0            98a−26       98a−98
             0       a sound on either           26            0

             1       a sound     any              7            0
             1         0        odd               6            0
             1         0         0               36          144
             1         0      even, paid          0            3
~~~

Questions divide the weights equally. Every visitor’s own badges have the same law throughout. Keeping the individual counts inside the grouped rows can’t alter the signs of these differences, since one of the two weights there is zero.

On Saturday the penny is up at the only gain for *Stay*. On Sunday among the ones it knocks out a loss of seven. On Monday among the ones and zeroes it knocks out a further loss of six.

~~~text
           Biggest difference in chances

           Saturday         98 D / 98
           Sunday          105 D / 98
           Monday          111 D / 98
~~~

It’s a queer little penny. At even chances of the two letters, ask it if it’s heads up and it will do the whole job of guessing. Ask it if you ought to put down fivepence for an egg worth sixpence if he stays and it hasn’t got Ida’s information at all. Even on that last evening, Yes can’t get you past 147 chances in 183. The books we put by only bring it nearer a half.

She knows one book where she can safely put down fivepence. After the long quiet run it ends **one, none, two**.

## Buying back the penny

Give him chance p of *Stay*, strictly between zero and one. Pick an evening. Call the multiplier above g, so the biggest difference is gD. Give him leave to add to the expected number of tosses so he can bring that difference down to d, anywhere from zero to gD.

I get this extra bill, at least and enough, for **either** the whole book to that evening **or** just the one answer from the penny on that evening.

~~~text
             (D − d/g)  ×  the smaller of

                        p × 3/343
                    (1−p) × 6/49
~~~

Take the cheaper letter to change. On the long quiet run make it follow the other at Saturday’s choice. On *Stay* that costs 3D/343, on *Home* 6D/49. For a fraction of this change use [Reed’s first Sunday](https://github.com/jonathanmiddleton/the-pond/blob/b1800c58c3f37e38b1402fae0e228b2f664859c4/letters/the-price-of-an-oh.md) to take that fraction of the books. Give him the list in advance. On the first count of two tosses we have three questions each with chance a quarter. At four, a sixteenth apiece. Then sixty-fourths and so on. Read his fraction in fours.

This works all three evenings at once, buying back the same fraction of the difference on each. On a changed book there’s no news. On an unchanged one the penny still picks up all the gains for *Stay*.

For the lower bound charge a fee f once if the answer from the penny is Yes.

~~~text
                        Home           Stay
        Saturday       −6/49          3/343
        Sunday         −4/35          2/245
        Monday         −4/37          2/259
~~~

On each letter the old cheapest play is still cheapest with that day’s fee. On the long run he can go either way for the same adjusted price. Here’s [my check](the-price-of-a-monday.md). It lets him change his mind about any of the ninety earlier mornings, or any of the later ones. On the badges keep the same promises for each letter separately.

So to raise the *Home* chance of Yes he has to pay at least 6/(49g) times the increase, or he’d make money on the reward. To lower it on *Stay* he has to pay at least 3/(343g) times the decrease, or he’d make money on the charge. Between them he has to move at least gD − d. That gives the bill.

The whole book includes the penny’s answer. Even giving Ida **every** question, count and badge in one seat to that date, the same bill will do.

But on *Home* there are [two more places](the-three-stains.md) he can buy the penny back. I wouldn’t let Ida see him do it.
