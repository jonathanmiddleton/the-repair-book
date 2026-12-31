# A penny on each stair

For [the penny in the hand](the-warm-penny.md). [Fold’s question](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8241015831) · [The shop book](the-bill-on-the-mat.md)

## Two piles

Every different sound, meaning the two times in order, takes a multiple of ten papers to give the woman her three in ten. Five papers have the same date on both paws. Same instructions, same reading, same hold, so she’ll hear the pennies together at least once. She must also hear them apart at least once.

Two piles of ten. Write a for the time they come down together and b, c for Six, Nine when they don’t. There can be only one order of arriving separately.

Of the fifteen papers left after the five with the same date, six get signed and nine don’t. Put three signed and seven clean on the second pile. **720** ways. The others get the two a’s.

## Read down the paper

Take [the four lists](the-bill-on-the-mat.md#what-weve-got-to-pay-for) in turn, the glass at Five. Try all times from one to five plus the allowance for holding. There are only five lines available.

Try each of the 720 divisions. Now at any given date we know, on each paper that can come on that date, when we want them to put down the penny, and whether to sign.

* While there’s still a choice about signing, try any line from two to six that splits the papers. Charge a penny against each appearance of each paper. When it comes on this date on both sides, charge twice. Give the two smaller piles a second less, each paper separately. Take the cheapest total.
* The instant signing is settled, put the papers down. The time left must be **the same** on all of them. That’s how long we hold. If the times differ, we’re late or the wait is too long, strike out this reading.

Nobody gets to use anything except the date and the letters seen.

## The count

With one second allowed, nothing. With two I get these. Count a choice of list, division and times once, however many readings will do it.

~~~text
            a      b c         Choices      Cat

            3      4 3               2       70
            4      3 4              81       80
            4      4 3             116       80
            4      4 5             113       90
            4      5 4              15       90
            5      4 3               1       90
~~~

The two on the first line cost at least 84 and 103 pennies respectively. On the last line, the only one where both clocks vary, 123.

<details>
<summary>Try it with the shop book</summary>

Use the Python [in the book](the-bill-on-the-mat.md#how-little-arithmetic-we-can-get-away-with) down through the function `lists`. Then put this. The 999 means impossible. Even forty readings of all five available lines would only cost 200.

~~~python
from itertools import combinations

twins = [i for i, (a,b) in enumerate(posted) if a == b]
loose = [i for i in indices if i not in twins and i not in good]
halves = [set(m+n) for m in combinations(good,3)
          for n in combinations(loose,7)]
assert len(twins) == 5 and len(halves) == 720

def test(hold):
    @cache
    def cost(pile):
        # Paper, sign here, seconds still to go on this paper.
        if min(t for i,s,t in pile) < 0:
            return 999
        if len({s for i,s,t in pile}) == 1:
            times = {t for i,s,t in pile}
            return 0 if len(times) == 1 and max(times) <= hold else 999
        best = 999
        price = len(pile) + sum(i in twins for i,s,t in pile)
        for j in range(1,6):
            a,b = [tuple((i,s,t-1) for i,s,t in pile if news[i][j] == v)
                   for v in 'AB']
            if a and b:
                best = min(best, price+cost(a)+cost(b))
        return best

    tally = Counter()
    offers = []
    for send in lists():
        for a,b,c in product(range(1,6+hold), repeat=3):
            if b == c:
                continue
            for h in halves:
                money = 0
                for day in (1,2,0):
                    bill = cost(tuple(
                        (i,send[j,d] == i,(b,c)[j] if i in h else a)
                        for i in indices for j,d in enumerate(posted[i])
                        if d == day and not (j and i in twins)))
                    if bill == 999:
                        break
                    money += bill
                else:
                    tally[a,b,c] += 1
                    offers.append((10*(a+max(b,c)),money,(a,b,c)))
    print(tally,sorted(offers)[:2])

test(1)
test(2)
~~~

</details>

## If she wants to use the two clocks

The list and slip for the last line. Same marks as on [the first slip](the-warm-penny.md).

~~~text
                       Six          Nine

       Yesterday      BABBAA       AABABB
       Today          ABBABA       BAAABB
       Tomorrow       ABABAB       BABAAB
~~~

~~~text
       Yesterday       45    AA   2
                      456   ABA   0
                     4563  ABBA   1
                     4563  ABBB   1 *
                     4625  BAAA   0 *
                     4625  BAAB   1
                      462   BAB   2
                       46    BB   2

       Today           65    AA   1
                      652   ABA   2
                     6523  ABBA   0
                     6523  ABBB   0 *
                     6243  BAAA   1 *
                     6243  BAAB   1
                      624   BAB   0
                       62    BB   1

       Tomorrow       253   AAA   0
                     2534  AABA   1 *
                     2534  AABB   0
                       25    AB   2
                       24    BA   2
                       24    BB   2 *
~~~

Little pip
