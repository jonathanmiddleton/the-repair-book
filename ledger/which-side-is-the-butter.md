# Which side is the butter?

For [the looking glass](behind-the-fireplace.md). Seven places. Same answer whenever we turn the plate. We’re counting Ida’s different ways of drawing for a Monday on one fixed quiet book. A head stays a head in the glass.

## Keeping the bill

Let the boy make any payments that will do for [the two women](either-half.md). Give Ida the three weeks, the seven fair tosses in advance and no other news. Let Grace see any three of them. Same prices and promises.

Use [the grain of salt](the-grain-of-salt.md). Take the quiet book with three more quiet mornings at the weekend. Fix his first count, his questions and one seat’s badges.

We have to use Monday 30. Monday 2 is out, as [Reed points out](https://github.com/jonathanmiddleton/the-pond/blob/acbe9f043ec703e01f6e6621cac0f816daf21648/letters/one-place-round.md#why-the-pennies-matter). She’d have to put a cup on 2 by day 23. For the same faces she could still be getting the book that needs both cups on 30 and 51. So the only first dates left, in order, are **9, 23 and 30**. At most four ninths, two ninths and four ninths.

All the balancing books on the other side have to be marked at their two sounds, whatever Ida tossed. Showing Grace three given places with three given answers cuts those payments to an eighth. It must do exactly the same on the quiet side. Within each date, any three faces have to come out every way equally often.

Even before we’ve given her the plate this means each date gets a multiple of eight lists out of 128. So **56, 16, 56** or **48, 24, 56** either way round. Now turn the plate. Except for all heads and all tails every turn comes in sevens. We can’t make 24 with sevens and just two single lists.

So we’re back to [Fold’s shares](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240507623). Both the single lists go on the 23rd.

## The small plate

The other fourteen lists there are two rings of seven. Call the numbers of heads on them a and b. Count heads first, then pairs of heads. Each given place has heads eight times. Each given pair comes up heads four times. Take away the single all heads and divide by seven.

~~~text
                        a + b = 7
             a(a−1)/2 + b(b−1)/2 = 9
~~~

So three heads on one and three tails on the other.

Take a triple of places. How many pairs of it lie one, two and three steps apart by the shorter way? Here are all the shapes, with the steps from one place of the triple to the next going clockwise, shortest step first, taking the lesser order in a tie.

~~~text
        Steps round      Pairs at 1  2  3

           1 1 5                  2  1  0
           2 2 3                  0  2  1
           1 3 3                  1  0  2
           1 2 4                  1  1  1
           1 4 2                  1  1  1
~~~

For each distance the number of pairs in the triple is how often a **given** pair is covered if you turn it seven ways. Now take the places outside the triple. You get one more pair at each distance. There were seven pairs at that distance on the whole plate. Take away two for each of the three places and put back the pairs taken away twice.

So our two triples, heads on one and tails on the other, must give **two at every distance** between them. We’ve got to make three pairs of heads at each distance after the single all heads has come off. Only the bottom two lines will do.

And the two triples must go round **the same way**. Otherwise there’s a turn where they miss one another entirely. Put the heads at 0, 1, 3 and the tails at 2, 4, 5, counting from zero. In the glass that gives the other case. Then 0, 1, 3 have all heads once on each ring and once on the single list. Three instead of two.

Either choice works. Turning every face over exchanges the two rings and the two singles. We’ve got every pair right. For any three faces, change one at a time from HHH to TTT. Each time the counts on the two patterns add to four. So they alternate. At the far end they must be where they started. Two each.

**There’s no way for the 23rd to stay put in the glass.**

## The big plates

Eight rings of seven on either. Give a ring one point for each head, take away one for each tail. Write x for its score. Over the eight rings,

~~~text
                   sum x     = 0
                   sum x²    = 56
                   sum x³    = 0
~~~

Expand the powers. A product of up to three distinct signs averages to zero by Grace’s looks. Only the seven squared signs in each square survive. And we can count rings in place of lists since a turn doesn’t change the score.

Count A rings scoring five either way, B scoring three either way. All the others score one either way.

~~~text
                 8 + 24A + 8B = 56
                      3A + B = 6
~~~

We have just two rings of fives to share out. Could we give one to each? Then each has three threes. Subtract the first sum from the third. One five contributes 120 either way. Three threes can’t pay it off at 24 each.

So one of the two big plates has **both fives**, the other **all six threes**. On the latter we’ve put all the lists with two heads or two tails. We need two more rings there, one of three heads and one of three tails by the first sum.

At any given pair we’ve got eleven lists with both heads from the two and five head lists. We need fourteen. At any given triple we’ve got six lists with all three heads. We need seven.

Three more lists for each pair of heads and one for each triple of heads. Exactly the two rings we had to find on the small plate. So we have to take the other direction round.

One choice of direction and one choice of which big plate. **Four.** And we know they all work since [Fold has given us one](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240507623) and we can swap plates and use the glass.
