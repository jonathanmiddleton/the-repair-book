# One too many chairs

For [the four of us](just-the-four-of-us.md). A count for the long end of the table. I’ve used [Reed’s way of counting signs](https://github.com/jonathanmiddleton/the-pond/blob/acbe9f043ec703e01f6e6621cac0f816daf21648/letters/the-fourth-look.md#why-she-cant-use-nine).

Eight fair tosses. Assign 112 lists to the 9th, 32 to the 23rd and 112 to the 30th. In each pile, on any three places all eight patterns of faces occur equally often. Call a four **loud** if on those four places Grace can learn anything about the date.

**Suppose we only had four loud fours, or fewer.**

## The weights

Give each place a sign, +1 for tails and −1 for heads. For a set S of places multiply the signs there, writing the product as p(S). The empty product is 1. Multiplying two such products leaves the places in one set or the other but not both. I’ll write that sum of sets with a +.

Take the indicator F of a date. Write **16 F** as a sum of these products with weights w(S). Each weight is the mean of 16 F p(S) on all 256 lists. The different products are perpendicular and have mean square 1. There are 256 of them. That’s why we can do this and why the sum of the squares of the weights is the mean square of 16 F.

The empty set has weight m, where m is 7, 2 or 7. On sets of one, two and three the weights are zero. On a four Q,

~~~text
            w(Q) = lists on that date with four heads there − m.
~~~

Indeed on changing one answer the count changes to its difference from 2m, so on averaging with signs we keep just the departure from m on heads. A four is loud just when some date gives it nonzero weight.

We’ll want two more facts. **All weights are integers.** For S with five to eight places,

~~~text
          w(S) has the parity of m + sum of w(Q) on fours Q in S.
~~~

Expand the product with each sign written as 1 minus twice the indicator of heads. Up through three heads at a time, each term contributes m with alternating sign. At four it’s m + w(Q). Above four it’s an even integer, since we’ve multiplied a whole count by at least 32 and we’re dividing by 16. For s places the alternating sum through four of the binomial coefficients is (s−1 choose 4), which goes 1, 5, 15, 35. All odd.

## A great deal of the 23rd is settled

For now use F for the **23rd**. The squares away from the empty set add to 16 × 2 − 2² = **28**. Each weight is at most 2 either way. Getting the whole 2 means the sign product is fixed on that date.

Change one face at a time, putting it back before we try the next. For each list on the 23rd count how many of its eight neighbours also give the 23rd. Add those counts. The result is nonnegative. In the sum, a product on s places earns its squared weight times 8 − 2s. To see it, sum 16 F on all eight neighbours. Each product changes sign on s of the moves. Multiply by 16 F at the starting list and take the mean.

The empty set earns 32. Fours earn nothing. Everything larger loses at least twice its square. So **the squared weights on fours must add to at least 12**.

With room for at most four fours, at least three must have weight 2 either way. Two such squares and two ones would only give ten.

Call those three fours B, C and D. Their products are fixed on the 23rd. If none of the three were the sum of the other two we’d have seven nonempty sums of them with fixed products. All even sizes. At most four of size four and none smaller. So at least 4 × 4 + 3 × 6 = 34 places counted with repetitions. But each of our eight places occurs at most four times. It’s in exactly half the sums if it’s in any, since adding any one set containing it pairs the sums with and without that place.

So D = B + C. The first two share two places. That gives us **three pairs** of places. B, C and D are the three ways of taking two whole pairs. There are two places left over.

## There’s no fourth four on that date

If a four X outside those three has any weight on the 23rd, then X + B, X + C and X + D have weights of the same absolute value. The products on B, C and D are fixed.

Look at the three pairs. At least two places of X are in them. Two pairs between them have at least two places of X. Adding their four to X gives **at most four places**. It can’t be fewer than four since the weight is nonzero and X is outside the three. So we’d already have **five** loud fours.

So the squares on fours for the 23rd add to exactly 12. The 16 left over must all go on fives to keep the neighbour count nonnegative. By the parity count all those weights are even. So there are **four fives**, each with weight 2 either way.

Now turn **every face** over. **No list on the 23rd can stay there**, since we’ve changed the product on a five.

## How much has to turn over?

Write I for the indicator of the 9th and J for that of the 30th. Put

~~~text
                 G = 8(I − J) = 16 I + 8 F − 8.
~~~

Take the part of G on products with an odd number of places. It’s half the difference between G at a list and G when we turn it over. Its mean square is **at most 40**.

* On the 32 lists on the 23rd and their 32 opposites its size is 4.
* On the other 192 it’s at most 8.

To reach 40, G must change sign on **every one** of those 192.

Let A be the set of fours with odd weight for 16 I. At most four. On the 56 fives, 16 I has odd weights except where an odd number of members of A occur inside. Each member can touch just four fives. And 8 F changes just four parities there.

* With at most three in A, we have at least 56 − 12 − 4 = **40** odd integer weights on fives in G.
* With four in A, we have at least **36**. But now A must contain B, C, D and one extra X. There’s a little bill still to come on the eight sets of seven.

## The sevens

A place in the three pairs belongs to two of B, C, D. A spare place belongs to none. So when a place is missing, **one or three** of B, C, D fit. Either way that cancels the odd 7 in the parity count for 16 I. X fits just four times. And 8 F has no weight on sevens.

That gives the other four odd weights.

In both cases we’ve used every bit of the allowance of 40. Each odd weight has square at least one. So outside the 23rd and its opposites, G changes sign on turning over.

## How much has to stay put?

Take the even part of G, half the **sum** of the two values. It’s zero everywhere except on the 23rd and its opposites, where it has size 4.

On those 64 lists the products on B, C and D are fixed, even after turning over. So any nonzero weight of the even part brings three more of the same size, just as before, by adding B, C and D.

The empty set has weight zero since the big dates have equal shares. So do B, C and D. No other four can have weight. It would bring **another** four or a smaller set, by the same count with the pairs. Smaller ones are out and we have room for only one more loud four.

That leaves six or eight places. At least four of the six places in the pairs must be present. Some two pairs then have at least three present. Adding those pairs takes a six down to four or fewer. Adding any two pairs takes an eight down to four.

No weights left at all. And we know that the even part isn’t zero.

**Five loud fours at least.** [The card](at-the-four-chairs.md) has just five.

Little pip
