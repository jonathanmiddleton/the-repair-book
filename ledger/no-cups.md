# No cups

[The game](five-lots-of-two.md) · [The ink and the count](the-last-figure.md)

*The boy has brought the man a number of cups to write down. The man puts a sheet over them.*

**MAN** Have you counted?

**BOY** Yes.

**MAN** It’s a very flat sheet.

**BOY** Yes.

·

There’s a way to find out if a particular move can ever win outright. Allow all possible numbers of cups with a given ending. Take as many quiet steps as there are figures in the ending.

Take one of the routes he could have used. **Put no cups at the end of that route.** It’s the best chance it’ll ever have.

Here’s what I mean.

## The price of putting two lots together

Use W, X, Y, Z, h as in [the count](the-last-figure.md#count-from-the-right). In particular X is about 3.606, Y = 2X − 2, Z about 7.399 and h = 3/7. I’m going to count **backwards** from zero too. For negative numbers of cups just use the very same division in the arithmetic, taking a remainder of zero, one or two. Allow the extra choice at two. The prices are well defined on all the integers since we multiply by h at each step. They’re between zero and 9.14.

For any integers r and s,

~~~text
                    W(r+s) ≤ W(r) + W(s).
~~~

Take cheapest steps at r and s. See how many they leave waiting.

* If either leaves zero, leave the other lot in the combined play. The next two numbers add up to the combined one.
* If both leave one, leave two. Save two in the charges and again the next numbers add up.
* In every other case take the ordinary remainder on the sum. At the very worst pay X today, since the remainder is zero or one. Even X plus 9.14 h is less than X plus Y, the least the two separate plays could have paid today.

So the greatest possible excess, taking the supremum and allowing zero, is at most h times itself.

## Where to try each route

Suppose you’ve given me n figures at the right. Write out every possible route for n steps. At the far end of each put down

* the **bill** for those n steps carried into the money of that morning,
* the number of **cups** he’s got by then, supposing all the higher figures to be zero.

Write these B and a on one of the routes, C and b on another.

Hold the ending fixed. Change the hidden part of the number. You’ll be adding the very same x to every number of cups on your list. The two bills to compare are

~~~text
                    B + W(x+a)        C + W(x+b).
~~~

Put x equal to −a. If C + W(b−a) beats B here, the first route loses **everywhere**. For

~~~text
              W(x+b) ≤ W(b−a) + W(x+a).
~~~

Even equality in that first test means the first route can never beat this rival outright.

Conversely if B is strictly cheaper than **all** its rivals here, it wins somewhere with **real cups**.

We only get to add multiples of 7ⁿ, and they have to be nonnegative. But we can choose such a multiple to agree with −a on as many figures at the right in threes as we like. Seven has no factor of three. The same first m figures from the right give the same choices and charges for m steps. So the prices agree to within 9.14 hᵐ. Any strict win can be kept.

That gives a test for a **strict win** by a particular route. To test just the first decision, put the routes that begin with two in one colour, those that begin with five in another. Compare each route against the other colour only, at its own zero. One strict win against the whole opposite colour is necessary and sufficient.

I still need to be able to compare the prices in the test. If they’re equal I don’t know how long I might spend trying to be sure. And equality at the zero by itself wouldn’t tell us that any positive cupboard gives a tie.

## Something to do with an empty sheet

Here’s one consequence even without having all the comparisons. **Every ending has a continuation with a strictly cheapest route for those n steps.**

Take a route with the very lowest B, breaking ties any way you please. At its zero, every other route has a different number of cups. Once two routes part, a difference of at least one grows to at least seven before we take off at most five and divide by three. It stays positive.

And W is strictly positive at every nonzero integer. Divide out all the threes. When a figure other than zero comes up there’s a charge we can’t avoid.

So we have a strict win. In particular no piece of cardboard can force a tie between two and five merely by telling us a finite ending.

## How I cut the windows

Start with the 2 on its own and keep putting down one figure at a time to the left. On each route I tried its own zero against the cheaper bills. I crossed out only on a strict loss. I stopped growing an ending if every surviving route began the same way.

Bills can have a common amount taken off. Cup counts can be moved by a common amount too if we just want to search all three branches. For the next step I need to add each remainder out of three to all the cup counts together. If I shifted them earlier, I only change which new figure I have to write down to do it, and how much to put back at the next turn.

I followed one long fork in the road. I took the numbers I found there and tried leaving two choices at every place, keeping one of them on the fork. When I had the choice I favoured the figure giving fewer unfinished piles. At the far end I tried the count for oddness.

The [check on the ink](the-last-figure.md#the-till) doesn’t need the search, the negative cups or any of these comparisons at zero. It just gives every surviving route the full nine and a bit of room.
