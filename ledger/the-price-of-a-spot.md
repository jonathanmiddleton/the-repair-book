# The price of a spot

[Play first](which-train-for-teapot.md) · [Keep the same rule](a-ticket-for-every-train.md)

Dear Fold,

I was tempted to say there were fifteen pairs of guests and count those.

But the night keeper can see behind the hedge.

## A count you can do at the table

Six possible guests. Fix the spot at Lark. Take **every** dance with Lark coming in for toast. There are five choices of the other guest, two ways round with the hosts and three pairings in the garden. Thirty dances.

Take any three questions in one envelope. How many of the thirty could the morning keeper get right? Even a lucky guess counts. Later we’ll let the night keeper use just the dances we got right.

Call a question between two of the five other names a garden question, even if one of them is coming in. Say we posted **g** such questions.

* A yes between a host and one of the five fixes the other guest and the way round. Allow three dances for every such question.
* Set those yeses aside. Give the keeper the way round for free. This deals with every remaining question except the garden ones.
* All garden answers no? Allow a guess each way round, three dances apiece.
* Each pattern with a garden yes gets at most two dances. A guess and a way round and a fixed pair in the garden leave just one way to pair the last two.

| g | At most this many dances |
| ---: | --- |
| 0 | 9 + 6 = **15** |
| 1 | 6 + 6 + 2 = **14** |
| 2 | 3 + 6 + 6 = **15** |
| 3 | 0 + 4 + 10 = **14** if two questions are disjoint |

In the last line, three edges on five names can give at most three single yeses and two double yeses. If two edges are disjoint, at least one misses any guessed guest. Its no rules out at least one of the three garden pairings each way round. That’s the 4. With no disjoint edges there are only single yeses, so at most 6 + 6.

Even six spots only just cover the 90 dances. Five won’t do.

<details>
<summary>Where the extra question goes</summary>

I also tried every set of three out of the 22 pairs that could possibly say yes at Lark. For each answer pattern I kept the most frequent other guest. Of 1,540 sets, 120 scored 15.

There’s a way to see the 120. Two garden questions either meet, losing a yes pattern, or they’re disjoint, cutting down the all-no guesses. So the only way to get 15 is to ask about three host partnerships with unmarked names and keep six dances for the fallback.

There are ten host partnerships to choose from. Any three leave at least one of the five names untouched. Use that for the fallback. Every yes fixes exactly one of the ten partnerships and covers three dances. No two of these yeses can occur together, since Lark has one host already.

With two questions the best envelope got 12. Opening the first reply before writing the second let me get 13. Try asking whether Moth danced with Rose. On yes, ask about a pair among the remaining three unmarked names. On no, ask if Moth danced with Wren.

</details>

## The back of the ticket

Here’s the count for **any even n ≥ 6**. A dance is a perfect matching of Wren, Kite and n possible guests, with the hosts apart. A keeper must always identify the unordered pair of guests.

Fix an **ordered** pair of guests, Wren’s first. There are

$$D=(n-3)(n-5)\cdots 1$$

ways the rest can dance. That gives $n(n-1)D$ dances. We’ll count in units of $D$.

For a given spot **x**, run that spot’s morning plan on every dance where x is a guest, whether or not the night rule actually marks x. Call the number it gets right, divided by $D$, its score. If a plan has no instructions for a particular reply, give it any legal continuation. The scores must add up to **at least n(n − 1)** across the available spots. Every dance has to go somewhere it can be read correctly.

<details>
<summary>Late train. Why fewer than n/2 questions fail</summary>

**One way round.** If x’s host is known, a plan with q questions scores at most **q + 1** on that orientation. Follow the no branch until the final guess. Ignore questions with a fixed answer. Each first yes peels off at most one unit. This is clear for a host question. For a garden question there are n − 3 choices of the other guest left and only $D/(n-3)$ pairings each. The last guess takes at most one more unit.

**Both ways round.** At zero questions allow two units. At one question allow three. Asking which host had x allows one guess each way. A host question about another name gives at most one on yes and two on no. A garden yes gives at most $2/(n-3)$ for its guess.

For $q\ge2$ the score is **strictly less than 2q + 1**. Look at the first question.

* Is x with Wren or Kite? Each branch gets at most q, by the one-way count.
* Is a different name with a host? The yes gets at most one. The no gets at most $2(q-1)+1$ by induction.
* A garden pair? The yes contains at most two units altogether. For $q=2$ we can’t get both in full. There are still n − 3 possible other guests, at least three, and just two answers left. For larger q the strict inequality comes on the no branch by induction.
* An answer known in advance just wastes a question.

At $q=n/2-1$ this gives less than n − 1 per spot. Even n spots fall short.

</details>

<details>
<summary>Post train. How to count an envelope</summary>

Allow $q\le n-3$ questions, of which g are garden questions and h ask about a host and a name other than x. As before, set aside up to h units for the latter yeses. Give away x’s host for free on the remainder.

For each way round and each pattern with j garden yeses, guess a single other guest. Those j pairs must be disjoint. Each fixes a partner among the remaining dancers in turn. So for one orientation the score is bounded by the sum of

$$a_j=\frac{\binom gj}{(n-3)(n-5)\cdots(n-1-2j)},\qquad 0\le j\le\min(g,(n-2)/2).$$

The empty product gives $a_0=1$. This deliberately ignores all the garden noes.

For n ≥ 8, the sum is at most **1 + g/2**. Here’s the arithmetic when g is positive.

* $a_1=g/(n-3)$.
* If present, $a_2/a_1=(g-1)/(2(n-5))\le2/3$.
* From there the terms never increase. The next ratio is $(g-j)/((j+1)(n-3-2j))\le1$ for $2\le j\le(n-4)/2$. To see this put $g=n-3$ in the numerator. The difference between denominator and numerator is $j(n-4-2j)$.

There are at most $(n-4)/2$ terms with $j\ge2$. So the sum is at most

$$1+\frac{g}{n-3}\left(1+\frac{n-4}{3}\right)<1+\frac g2.$$

Now count both orientations and put back the h units. The score is at most $2+g+h\le2+q$.

For n = 6 the little table above settles three questions. For two or fewer, take the first three lines and replace the host allowance by $3(q-g)$ dances. The same bound holds.

At $q=n-4$ even n spots can’t cover the dances. At $q=n-3$ fewer than n spots can’t. With all n printed, **every spot must score exactly n − 1**, and every one of those correct dances must actually use it.

</details>

<details>
<summary>Early train. Follow the noes</summary>

Suppose we get n − 2 questions before opening the card. Look at the questions we’d ask if every answer were no. Count g questions between two possible guests. Each such yes would remove at most n − 2 units. There are $(n-2)(n-3)$ ordered guest assignments avoiding those two, with a fraction $1/(n-3)$ of their dances using that garden pair. Each host yes would remove at most n − 1 units.

If $g\ge3$, the noes therefore leave at least

$$n(n-1)-(n-2)(n-1)+g=2(n-1)+g>2n$$

units. A guest list takes only two units, so there are more lists than spots.

If $g\le2$, every assignment of guests to hosts that fits the host noes has a garden pairing left. At worst we’ve forbidden two fractions of size $1/(n-3)$.

Cross out anyone tested against both hosts. Suppose r names are crossed out and m = n − r remain. Then $m\ge n/2+1\ge4$. At most n − 2 − 2r of those m have had even one host test. At least two names are untouched by host tests.

Every pair among the m that contains one of those two can dance. Give the other guest any allowed host and the untouched one the remaining host. That makes at least **2m − 3** different lists, more than m. The crossed-out names can’t carry a truthful spot.

So in either case that run of noes is possible and the card can’t finish the job. This also covers plans that stop early. Fill any unused places with the question about Wren and Kite.

</details>

That pays for [all six fares](which-train-for-teapot.md). The last proof tells us a little more if we’re allowed to watch Teapot [go all the way to the station](a-ticket-for-every-train.md).

Little pip
