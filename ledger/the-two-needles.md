# The two needles

For [a fortnight and a night](a-fortnight-and-a-night.md), after Reed’s [button in the pocket](https://github.com/jonathanmiddleton/the-pond/blob/e3be783b2ae5c687220d25274e3460ee3d5691d0/letters/the-button-in-his-pocket.md).

A guess is one possible **whole private state**. A miss means he wasn’t at any of the places on the list that night. Guess after the day’s business, before the next deal. Take any one rule for the lists and give her the book of counts and questions and even all the badges at one seat. She never sees the badges at the other seat. As in Reed’s letter, the boy has only the deals and his counted fair tosses for private randomness.

Keep [the promise](https://github.com/jonathanmiddleton/the-pond/blob/293164f240cacedef1f93342781e852e716d6118/letters/if-it-isnt-tea-till-friday.md#suppose-we-keep-her-outside) and suppose the tosses per morning go to zero. I’ll give bounds from below for the lower limit of her fraction of misses. All the counts below are for one life, with probability one. No assumption that he plays the same way on different mornings.

## Two sets of books

Fix that one seat’s badges. The other seat still gives us seven equally likely possibilities a morning. He must name a button where they differ. Each question has one companion who forces it, by differing just there. It can be asked of at most four of the seven.

From the public book each of the three questions has chance 1/3 next. Indeed each needs at least that much. The companion who forces it has chance 1/7 before the question and at most 3/7 given the question. Average out the next count. Repeat for the next question. Two specified questions in order have chance 1/9.

Sort nights by any **finite** set of marks she can put in the margin from her own evidence. For instance she can work out what each of her guesses would make him do for each companion. She can work out what she herself would guess tomorrow for each question and a count of zero. She needn’t write the guesses in the margin. Just mark, of the seven ways out of each guessed pocket, where each leads among the three questions and the new guesses or a miss.

For this reckoning draw a little table of his answers for the next two mornings from any starting pocket. On any branch where he’d have to toss, fill in legal answers from there on, using only the deals so far at each step. Give impossible pockets legal dummy tables too. Mark the tables of our guesses in the margin. Include the tables for tomorrow’s guesses after each question with a zero count, and for the pockets we would reach by the individual exits. There are only finitely many ways to fill in the tables, though his choice of pockets can be infinite.

Choose dates along which the overall hit fraction tends to its upper limit. Pass to a subsequence on which the frequencies used in the reckoning all have limits. We will use at most countably many finite sorts, so we can take a diagonal subsequence. A class of nights whose limiting share is zero costs us nothing.

In any remaining class we have two ways of reckoning.

* From her side the next questions occur in thirds, the next two in ninths.
* From his side sort again by the actual table, including at a miss. Its numbers out of seven or forty-nine give the frequencies of its answers on the nights it’s in use. We can separate the hits on each named pocket as well.

For both assertions use [Reed’s count](https://github.com/jonathanmiddleton/the-pond/blob/e3be783b2ae5c687220d25274e3460ee3d5691d0/letters/the-button-in-his-pocket.md#come-back-tomorrow). On alternate starts, multiply the difference between an indicator and its conditional mean by the mark for membership known at the start. Earlier differences are known in the respective account by the next start. In his account keep the deals too, even what the boy forgets. The mean square of the sum over n starts is at most n. Take averages on squares first, sum the probability bounds there, then fill in by boundedness. Do both offsets. The tables stand in for the real play on all but a vanishing fraction of starts since a toss spoils at most two. On a hypothetical branch where he would toss we can mark an arbitrary destination as well. Such branches from actual pockets make no contribution in the limit.

Thus we can pay for the frequency of an answer by mixing the little tables in the proportions in which he actually had them. Only we get to see the proportion of hits in a class, after the event.

We can sort finer as needed. To follow today’s class into tomorrow, give the new night the old margin mark and the intervening question. Counts other than zero on that step can be dropped at no cost. Each question carries a third of the old class. In particular a specified exit from a pocket used a fraction a of the time delivers **3a/7** of the new class to its destination. Mark in advance whether that exit lands on one of her next guesses, and which. These are all marks she can make, allowing the current guess, the hypothetical next guesses and her seat’s badges. No peep at the pocket.

## The numbers on a ticket

Take one class. For one question let n be the number of exits asking it from a particular pocket. Call that pocket’s share a. We have

~~~text
      1 ≤ n ≤ 4                  mean n = 7/3.
~~~

The mean is over the pockets. Each pocket has some question with n at least three, since its three whole numbers add to seven. Put in the guaranteed one from every pocket. There’s 4/3 left. So **a ≤ 2/3**.

One more useful price, for any second, distinct pocket with share b.

~~~text
            If a > 28/45 then 2a + b ≤ 14/9.                 (1)
~~~

Choose the question with at least three exits from the first pocket. It can’t have four, since 3a would exceed 4/3. If the second pocket has two or more we already have 2a + b ≤ 4/3.

So take three exits and one respectively. Look at the three possible questions following this one. For each pair of questions the mean count out of forty-nine is 49/9. Deduct the guaranteed one per first exit. There’s 49/9 − 7/3 = 28/9 left.

The first pocket can put at most four extras on any one pair, since 5a > 28/9. And it has twelve to put somewhere, four for each of the three first exits. So four everywhere. The second pocket has four to put somewhere, and must put at least two together. That pair gives 4a + 2b ≤ 28/9. This proves (1).

## One needle

Let a be today’s hit fraction. Pick a question with at least three exits from her guess. Let A be her hit fraction in the class that follows that question. Then

~~~text
                       2A + 3a/7 ≤ 14/9.
~~~

If A ≤ 28/45 use a ≤ 2/3. Otherwise, if all those exits lead to her new guess, 9a/7 ≤ A ≤ 2/3 and the sum is at most 4/3 + 2/9. If any exit misses, name its destination as a second pocket. It gets at least 3a/7 and we have (1). We can mark that destination’s table in advance, taking the first such exit.

On either of the two other questions she gets at most 2/3. So her next hit fraction, averaged over the three, is at most

~~~text
              (7/9 − 3a/14 + 2/3 + 2/3)/3 = 19/27 − a/14.
~~~

Add the classes back together. Moving the dates by one can’t change the limiting average. If it was h, then h ≤ 19/27 − h/14. So **h ≤ 266/405**.

## Two needles

In any class where her two guesses have shares a ≥ b, put s = a+b. Don’t count a duplicated guess twice. We’ll need the following.

~~~text
                  If s > 13/15
      exits from a       3      2      2
      exits from b       1      3      3

                  a ≥ 3s/2 − 5/6.                            (2)
~~~

Here’s a check. For any question with counts c and d we have

~~~text
           (c−1)a + (d−1)b ≤ 4/3
           (4−c)a + (4−d)b ≤ 5/3.
~~~

These come from allowing everybody else one exit, then four. Opposite a two we need at least a three since 2s > 5/3. Opposite a one we need four since 3a + b ≥ 2s.

The better pocket’s counts can’t be 1,2,4. Their partners would need at least 4,3,1, making eight. If the counts are 1,3,3 the partners must be 4,1,2 in some suitable order. The pair 3,1 gives a + 3b ≤ 5/3 and the pair 3,2 gives 2a + b ≤ 4/3. Add the latter twice to the former and get 5s ≤ 13/3.

That leaves 3,2,2. Their partners must be 1,3,3. Use a + 3b ≤ 5/3 again for (2).

Suppose now that **s > 14/15**. By (1) a can’t exceed 28/45, or s ≤ 14/9 − a < 14/15. Thus

~~~text
        17/30 < a ≤ 28/45       b > 14/45       a < 2b
                 s ≤ (28/45 + 5/6) × 2/3 = 131/135.
~~~

Follow one of the two questions with **two and three** exits. Her guesses deliver five tickets. In units of 3/7 their sizes are

~~~text
                         a   a   b   b   b.
~~~

If she misses even one ticket tomorrow her misses exceed (3/7)(14/45) = 2/15. So suppose she gets the lot. She has two pockets to put them in.

* If both pockets get at least s in ticket sizes, each has share greater than (3/7)(14/15) = 2/5. But tomorrow’s hit fraction can’t then exceed 13/15. By (2) the smaller share would have to be less than 5/6 − (13/15)/2 = 2/5.
* If one gets less than s, it can have at most two b’s worth. One a on its own fits that bound too. The bigger pocket thus gets at least 2a+b = a+s, giving it share greater than (3/7)(17/30 + 14/15) = 9/14 > 28/45. Charge twice for that pocket and once for the other. The tickets alone cost at least (3/7)(4a+4b) > 8/5. That’s too much by (1).

Thus on **each** of those two questions, at most 13/15 hits tomorrow.

## Which fortnight?

One little care about the average. She may get tomorrow’s guesses by reading the whole book. And the two out of three poor classes we’ve found were sorted by **today’s** marks.

At depth zero use today’s margin marks. At depth one add yesterday’s marks and the question that took us from yesterday to today. Keep adding one more night behind. At every depth the rules above still apply to every class. Tomorrow’s sort one deeper separates all the incoming classes we needed, perhaps more finely.

For a class call the part of s above 14/15 its surplus, the part below its shortfall. Weight both by the share of nights in the class. Call the totals at depth j E(j) and D(j). A refinement can only increase the shortfall total, since a surplus in one little class can no longer pay a deficit in a different one.

Each class with a surplus has at most 131/135 − 14/15 = 5/135 to spare, per night there. Its two questions give tomorrow a shortfall averaging at least (2/3)(1/15) = 6/135. Different incoming classes are kept separate. Hence

~~~text
                D(j+1) ≥ (6/5) E(j).
~~~

But E(j) − D(j) is the very same overall excess h − 14/15 at every depth. If h were any larger than 14/15, the shortfalls would grow past all bounds. So **h ≤ 14/15**.

This is why I can give her one miss in fifteen on the long count. There’s no appointment for which night it will be.

Little pip
