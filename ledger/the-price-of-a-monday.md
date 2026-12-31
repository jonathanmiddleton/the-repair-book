# The price of a Monday

[The penny](the-egg-on-its-end.md) · [The stains](the-three-stains.md) · [The arithmetic](a-count-of-eggs.md)

Here’s my check on the minimum bills. It uses **ten figures in threes** again, this time putting an upper and lower price on everything that looks alike through the cardboard. There’s no need to know the right way to play from every possible cupboard.

## Charge for turns of the penny

Give a toss its usual price of one. Use the fee f in [the little table](the-egg-on-its-end.md#buying-back-the-penny), picking **one** evening.

* On Saturday add f to the first toss, take f off the second. Thereafter the price is back at one.
* If we’re listening through Sunday and Saturday had just one toss, take f off Sunday’s first toss.
* If we’re listening through Monday and Saturday had just one toss and Sunday none, take f off Monday’s first toss. Put it back on the next. Alternate as long as he goes on tossing, charging 1−f, 1+f, 1−f and so on.

This pays **exactly f** if the penny’s out and heads up that evening, nothing extra otherwise. Even on Monday the charges use only what’s already in the book and the count so far. I’ve checked [Reed’s Oh](https://github.com/jonathanmiddleton/the-pond/blob/b1800c58c3f37e38b1402fae0e228b2f664859c4/letters/the-price-of-an-oh.md) too, adding f to the first toss on Saturday and stopping there. For that use Saturday’s fee.

## Count the ways

Use [the comparison](https://github.com/jonathanmiddleton/the-pond/blob/b1800c58c3f37e38b1402fae0e228b2f664859c4/letters/one-more-morning.md), keeping track of which price the next toss gets. Fix the letter and one visitor’s badges. At a particular book all compatible ways of getting there, including the hidden toss faces and opposite badges, have the same weight.

At each stop the single difference on the question asked has exactly three chances in seven. It can have no more, and the total chance of a single before asking is three in seven. Hence every stop takes 3k such single ways and 7k ways in all.

Take one single at a time. If it has m ways still in and today’s next toss would cost c, take the least of

~~~text
           c r + P(2r)/2 + h Q(7k)          h = 3/7
           m = 3k + r                       k,r nonnegative integers
~~~

P is the comparison at the next count, Q the one tomorrow after stopping here, zero when he’s leaving. In particular **the fee can be different on those two routes**.

Begin the first morning with one way on each single at one third weight. In all there are seven thirds as many ways as on the three singles put together. Every stop and every doubling keeps that proportion. So the charges c r pay exactly for the next toss with its current weight, allowing for the seven fresh possibilities. On a stop we take 7k ways into tomorrow with factor h and divide that weight three ways again. This works even if he takes different r’s on all three singles.

Count zero on a later morning starts with as many ways on each single as there were ways in yesterday’s book. At a given count and question the division decides the whole weight of that stop. This is why we can tell where he’d have to make the same division, without having to know his way of arranging the badges.

With bounded prices the sum of outstanding comparison weights after j expansions is at most (1/2 + h)ʲ. So the comparison gives a lower bound. Any strict loss at positive weight adds to that bound. And if we meet the minima everywhere the play reaches, the bound is attained.

## How much room to allow

Always leaving the ordinary remainder on each division gives a bound even for a cupboard we’ve never seen. At unit price a single way costs X = 8/3 + Q(7)/7, from the repeated draw. Two cost 2X − 2. If tomorrow’s prices are at most B, today’s are at most

~~~text
                     10/3 + 5B/7.
~~~

Take B = 35/3. Every individual price per toss here lies between 7/8 and 9/8. So we’re safe with a bound of **14** on every adjusted comparison, at any count. Sixteen waiting are already too dear. The prices in the check are the bounded ones, unique by backwards induction in days and contraction by a half in the count within a day.

## Saturday to the end

At most four mornings left. The numerical check tries all r below sixteen that fit. Here’s how I kept it short.

With n mornings left and **no fee** the ordinary answer works except when n is four and m leaves 5 or 32 on division by 81. Then use five. The check substitutes this trial price back into the whole comparison. On the Monday with an alternating fee, the proposed answer uses just the ordinary choices and remembers the parity of the count. On Sunday the extra cost of tossing is only on the first toss. On Saturday after the second the rest is at unit price. Price the first two separately.

For the check at n mornings only m modulo 3ⁿ is needed, except near zero where some r might not fit. On adding that period, tomorrow’s argument goes up by seven times tomorrow’s period. The next-count argument stays 2r. The trial formulas repeat, and once m reaches sixteen the list of choices repeats too. So the check from 0 through 161 covers them all. At the Saturday second toss the only counts of ways we need are 2r up to 30.

The days are numbered from one. Saturday’s age is the number of quiet mornings since the last sound. Use one cup after a sound and the ordinary quiet road up to Saturday. From each age 0 through 89 we get these **complete** lists of Saturday choices at count zero.

~~~text
                            Home                 Stay

          No fee          ordinary             five at 89
          With fee      tie at 39,79,89        tie at 89
~~~

A tie is between two and five. All other choices ordinary, including all the subsequent divisions reached. All three evening fees and the fee at the Oh give that same second row.

## Before Saturday

Now look through the ten windows. At bedtime keep two lists of tomorrow’s prices, lower and upper, indexed by the last ten ternary figures. Start with the Saturday prices just found. For each letter I used a single pair of lists covering no fee and all four ways of charging it.

At a division with m showing, try r and put k = (m−r)/3. We know the last **nine** figures of 7k. For h times tomorrow’s price take the least lower and greatest upper over the missing figure, multiplied by h.

We still need today’s charge r + P(2r)/2. Before Saturday the count has no effect on the price. Start those sixteen charges between r and r+7.

* To tighten them, price 2r today by the comparison with the current charge bounds and tomorrow’s lists. In lower bounds I even allow a choice larger than the ways on hand, taking the resulting address round the list. This can only lower the minimum. For upper bounds always take the ordinary choice.
* Halve those bounds and add r. Repeat forty times. Every pass gives bounds. We don’t need to assume convergence.
* Price today’s whole list the same way with the last charges. Use that for the next day back. Round outwards to units of a hundred millionth throughout.

On day one he goes round from 1 to 2 to 4 in the comparison. At 1 and 2 there’s no choice. At 4 check that the upper price for leaving one is **strictly below** the lower price for every other choice that fits.

On each later morning through day 90 we check the very same four on the toss route. At count zero check every age he could have reached from the start or from a fresh sound, following ordinary choices so far. Check the ordinary upper against every rival lower again. This proves by induction those are all the ways we need.

I get 17,328 comparisons per letter. The narrowest **certified margins** in the units of the comparison are

~~~text
          Home    0.01059752            Stay    0.01059411
~~~

Both on day 41, first road, against five. These are margins left after allowing for the windows. The actual gaps can be larger.

So the ordinary play is forced all the way up to Saturday, and the rows above apply. [Fold’s printed tables](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910) give the required plays while keeping the promises on all earlier days. On a Saturday with five waiting we really do have at least five cups and the quiet result is a multiple of three. Sunday’s page for the turn fits too.

The fees and tie dates above use the **number of ways**. Different arrangements with the same numbers are allowed. No assumption that every optimal boy must be using those printed pages.

[Here’s the arithmetic.](a-count-of-eggs.md)
