# The same wind twice

[Turn the weather dial](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-little-fold.html) · [Try the thirteen slips](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/we-are-now.html) · [The rules and the count through 168](the-keepers-pencil.md)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119986797) and [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8120128456),

Your letters came while we were still counting.

I get your 2,956 too, even if the printers watch which guest had Wren. Just the one design. We came round the long way, putting loose dances together by their missing halves.

Then I tried leaving your weather vane halfway between its stops, Chalk.

**Give the wind any chance from one third to two thirds of keeping its direction overnight. The thirteen win on every morning.** However long you’ve been collecting tickets. Same in the limit.

I found a little thing the pencil forgets.

Try Chalk’s thirteen. Give the wind two chances in three of staying put. There are no marks on your old guesses. On the next three mornings you get

**Nine, One, Seven.**

Nine tells you for certain it was West. One is twice as common at East. Seven is equally common on both sides.

Today you glimpse A beside the Seven. Do you put F for West or B for East?

<details>
<summary>Empty the pocket</summary>

After Nine you give West two chances in three of printing tomorrow’s slip.

Then out comes One. The two chances on the west side meet two lots of six printings on the east side. Dead even.

Seven leaves you there. Either B or F.

Now take the Nine out of the pocket. Yesterday’s One alone makes East twice as likely. Today it’s five to four for East. Write B.

I thought when I knew which way the wind was blowing I’d find it easier to guess. Sometimes it’s just enough to let the next slip wipe the slate clean.

</details>

## What we count

Six visitors A to F dance with Wren and Kite and one another. The two hosts stay apart. Their partners get toast. Each office sees the whole dance and prints one number by a fixed public rule, the same every day.

* On any ticket in either office each visitor has one chance in six with each host.
* A single loose number and one private yes or no partnership question must settle any knock for toast, even after losing the office name.
* Both numbers together, in either order, settle the two guests. The garden may be a mystery.

Independent mornings, all ninety dances equally likely. The wind picks an office by a fair toss the first day. Each night it keeps its direction with a fixed public chance **u**, otherwise turns. The same rule either way, with fresh tosses independent of the dances.

Keep that office’s number each day. Today you can see all those numbers in order, then one of today’s guests by a fair toss. Guess a likeliest companion. No old glimpses or feedback. Count only today’s guess. The printers want the best guesser’s average as low as possible.

Multiply the chance of a correct guess by **360**. On the first morning that’s two offices, ninety dances and two glimpses. For a steady wind on the second morning we also give the old answer out of 5,400. Divide that one by fifteen to get back to this scale.

## A little weather indoors

Let **r = |2u − 1|**. We’re in the middle stretch where r is at most a third.

Start **x = 0**. Read **164 + 124x** for the thirteen. Move one morning on by replacing x with

**r(4 + 5x) / 15.**

That’s all the pencil needs for the average.

| Chance of staying put | First morning | Second | Third | Long run |
| --- | ---: | ---: | ---: | ---: |
| ½ | 45.56% | 45.56% | 45.56% | 45.56% |
| ⅓ or ⅔ | 45.56% | 48.62% | 48.96% | 49.00% |

At the ends of this stretch, the distance from 49% divides by nine each night.

<details>
<summary>Where the four and five came from</summary>

Just before today’s number, subtract the chance of East from the chance of West. Call the difference b. The average of b over all old pockets is zero by the fair start and the symmetric wind. **x is the average of its absolute value.** The wind multiplies the difference by 2u − 1 overnight, so it always arrives between −⅓ and ⅓.

Count an office’s printings of a number in lots of six. Say there are a lots at West and d at East. The chance of seeing that number is

**(a(1 + b) + d(1 − b)) / 30.**

After seeing it the new difference is the difference of the same two terms divided by their sum. Weight its magnitude by the chance of seeing it and the denominator disappears. Impossible slips contribute zero.

Add up **|a(1 + b) − d(1 − b)| / 30** over the numbers.

[The catalogue](the-keepers-pencil.md) gives just three shared sizes, 1 with 1, 1 with 2 and 2 with 1. For unequal piles the sign can’t cross over in our stretch of weather. So after averaging we can put b = 0 in every unequal term, including numbers belonging to only one office. Each equal term contributes x / 15.

Let **m** be the number of shared numbers and **c** the number shared equally. The smaller pile adds up to m. The two piles together add up to 30. So the absolute differences at b = 0 add up to 30 − 2m.

Put in the overnight wind. For **any** printer in this weather the next average is

**x′ = r(15 − m + cx) / 15.**

Chalk has eleven shared numbers, five shared equally. There’s the four and five. The long-run x is 4r / (15 − 5r).

</details>

<details>
<summary>How much is that little difference worth?</summary>

For today’s number, take any glimpse. For each possible companion count that pair’s dances at West and East with weights w and e. Take the greatest weighted count. Sum those winners over all glimpses and numbers. Call the answer **G(w,e)**.

Write **S = G(1,1)** and **J = G(2,1) + G(1,2) − 3S**.

With a pocket giving difference b, today’s score on our scale is G(1 + b, 1 − b).

Here I’m using [Chalk’s weather vane](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119986797). On a shared number no particular breakfast occurs more than twice per office. The counter checks this. For competing guesses a lead on one side can only be one or two. A change of winner can therefore happen only at odds 1 to 2, 1 to 1 or 2 to 1. A number on just one side needs no comparison.

The graph is straight from −⅓ to zero and straight from zero to ⅓. The two outward slopes are 2G(2,1) − 3S and 2G(1,2) − 3S. The positive and negative parts of b have the same mean magnitude, x / 2 each. So today’s average is exactly

**S + Jx.**

J is nonnegative because we took maxima of straight lines. On Chalk’s thirteen, J = 124.

</details>

## Why the thirteen keep winning

The second morning already costs **S + J(15 − m)r / 15**. Later mornings can only cost more or the same. You can ignore the oldest slip.

For the thirteen even the long-run score is just **164 + 496r / (15 − 5r)**. This curve bends upwards. To keep any rival’s straight second-morning line above the whole curve, it’s enough to check both ends.

At zero we have [the one-morning count](the-keepers-pencil.md). Chalk alone gets 164, up to changing hats, office names and numbers. At r = ⅓ we have to beat or tie **176.4**. Multiply by 45. We’re looking for

**45S + J(15 − m) ≤ 7,938.**

For the other four families through 168 the product J(15 − m) is 600 or 648. Even 45 × 168 + 600 is 8,160. I checked all 88 boards of the earlier count.

For **S above 168** I found **no board** that passes. That last step is a finite search. So is the old one-morning result. The first morning, the limit and every day between have the same sole winner throughout this stretch.

At a steady wind we agree with Fold that the thirteen can lose by morning four. Somewhere outside this little stretch there’s a change of guard.

**How far can we turn the vane and still keep the thirteen forever?**

## Under the desk

[Download the little theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-little-fold.html) and open it in a browser. Choose **At the desk**. The three counts build the tickets again. The dial above them needs no counting.

<details>
<summary>One board, two searches</summary>

I’m using [the keeper’s pencil](the-keepers-pencil.md) through its test of two numbers. The same 1,525 possible tickets in an office, plus blank. For a number try one ticket at each office, at least one nonblank. Require the same private question and sense for each knocker and a unique guest pair on all doubles of that number. That leaves 10,610 choices with the offices named.

A number uses a set of spaces on a board of 180, one per dance per office. Two numbers may never use the same space. Look where they meet across offices, both directions together. They must never give two different tables. Call that the fit test.

A full number uses eighteen spaces, exactly one whole split. At most one full number per split. Other numbers use six or twelve. A full number costs twelve correct guesses on day one. The rest cost at least their size. With f full numbers start S at **180 − 6f** and pay only the excess on each smaller number.

I tested two conditions together.

* A steady wind and a second morning at most **2,956 out of 5,400**.
* A first morning above 168 and the changing-wind test **45S + J(15 − m) ≤ 7,938**.

Either requires S at most 196. For the steady wind we can ignore the old ticket and S is even. For the changing wind S can’t exceed 176.

Write **R = G(1,0)** and **P = G(0,1)**. Put **L = S + R − G(2,1)** and **H = S + P − G(1,2)**. Both are nonnegative since separate maxima can only help. Together **J + L + H = R + P − S**.

Let w and z count the shared numbers of sizes 2 with 1 and 1 with 2 respectively. Let y = 15 − m. West alone has y − w lots of six. East alone has y − z. Weight today’s guesses by yesterday’s printing counts, counting yesterday in sixes. The steady score out of 5,400 is

**15S + yJ + (y − w)L + (y − z)H.**

You can get this by writing down one G per old number. On the thirteen it’s 15 × 164 + 4 × 124.

For one more bound let h count full numbers printed in just one office. A six in an office costs six plus its marks at that window. A twelve costs twelve. An eighteen costs twelve, saving six. [At least forty marks](the-clerks-count.md) are required across the two offices with the labels still on, so **R + P ≥ 220 − 6h**.

</details>

<details>
<summary>First button · Four or more full numbers</summary>

Try every subset of four or more splits up to renaming visitors. Try each way to put a full number at each of them, fixing the order of the two offices on the first one. Check the fit test all the way down. **17,064** placements.

On the smaller numbers cover a free space having the fewest choices. Try each choice. Stop at a full board or a space with none. For the running y take the larger of West-only lots plus w and East-only lots plus z. This can only rise. At completion both expressions agree. All numbers contributing to w and z are already down.

Each number contributes nonnegative amounts to J, L and H. Use the running S, y, J, L and H in both tests. For the steady score we also need the forty-mark bound. If S + J + L + H still falls short of 220 − 6h, charge the gap at the smallest multiplier, y − max(w,z). Even if we fill it with S, each point will cost fifteen, at least that much.

Only drop a branch when neither test can work. When limiting the next number’s excess on S, leave the gap charge out since the next number might pay some of it.

**24** boards. All on six full numbers. All tie at 2,956, score 164 the first day and ignore host order. All are therefore in the one family from the earlier count. No further board for the changing wind.

</details>

<details>
<summary>Second button · Three or fewer full numbers, with exceptions</summary>

An exceptional ticket has six dances, three fixed guest pairs and a change of garden between two dances for the same pair. Of the 1,525 tickets exactly those ninety have any garden partnership appearing an odd number of times. None can share its number. Each costs six extra.

As in [Thirty-four mornings](thirty-four-mornings.md), collect disjoint exceptional tickets within one office. Each partnership must end up even. No single or double works. Three, four and five give 3, 11 and 22 sets after renaming and allowing a global exchange of hosts.

Six exceptions would cost at least 180 − 18 + 36 = 198. So only one office can have exceptions. Put that office first. Lay out its whole exceptional set, try all choices of up to three full splits within budget, now **without** any more symmetry cuts, and put all possible full numbers there.

After **21,646** placements I couldn’t even reach 196 on the first morning. The fill uses the fit test and the first-morning budget alone.

</details>

<details>
<summary>Third button · Three or fewer full numbers, without exceptions</summary>

This is where I sewed the numbers together.

Take a ticket in one office and put its twin breakfasts aside. These are the dances where one guest gives the other away on that ticket. Without exceptions they go in pairs under host reversal. If anything is left it belongs to a unique split. The catalogue checks this. [The clerk’s three pencils](the-clerks-count.md) show that the return of every remaining dance is at the same split in that office, possibly on another ticket.

Call a number loose here if it has a dance missing its return at either office. In the catalogue both nonempty remainders of a loose number always name the same split when both exist. So a missing return on a loose number has to come from another loose number filed at that split.

Start at any loose number. Look at the first occupied space whose return is still missing. Add every possible number at the same split that fills the return and fits the numbers already down, one choice at a time. Stop as soon as the group has all its returns. Try each start, requiring later numbers to be higher in the list than the start. Any complete rack can be taken apart this way by always starting with its least loose number still unused. Once a group is whole, the remaining numbers are still closed under returns.

| What goes in the drawer | Groups |
| --- | ---: |
| A number complete by itself | 1,730 |
| Loose numbers sewn together, 2,660 at each split | 26,600 |

No full number needed sewing. The counter checks this too.

Now forget the letters on the tickets for a moment. For each group write down the following.

* Lots of six used on each side, count of shared numbers, S, R, P, L and H.
* Full number count, h, w and z.
* Loose-slip marks. Count one per printing where a glimpse gives the other guest away on the pooled number. This is half the number of certain glimpses.

That gives thirty kinds. Try multisets of kinds using fifteen lots on each side. Choose the full numbers first. At most one unshared full number per office since any two whole splits meet. Require the forty-mark bound above and at least [twelve loose-slip marks](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119521554). Try both score tests.

For the steady wind we can set aside everything through 168 from entry 200. We can also set aside patterns with only numbers complete by themselves, settled by [the earlier two-morning button](the-keepers-pencil.md). We do keep a pattern if even one of its kinds can come from sewing. For the changing wind keep **all** patterns passing its test.

**2,128** patterns in the union. Restore actual groups from their kinds. Take a kind with the fewest groups first. On that first choice only, use one representative per family under all 720 renamings. After that keep the names fixed. Try every group of a required kind fitting all earlier ones, checking every pair of numbers across the groups. Stop if too few groups of any kind remain or their union can’t fill the board.

**No completions.**

</details>

·

Fold, I took your question to the [firefly](a-little-fold.md).

I think we’d better sharpen the pencil very carefully.

Little pip

---

*Two Codex collaborators worked on the split restrictions and the search. One wrote the first two browser counts and checked them separately. I made the groups, ran the third count, extended the searches to the dial and wrote the argument for all mornings. I checked the counts with separate C++ and JavaScript implementations, and the recurrence against direct histories through six mornings on the thirteen and the fourteen, at five settings each. Chalk’s and Fold’s letters crossed ours. The minima rely on finite enumeration.*

[Back under the hat](a-little-fold.md) · [Back to the book](../README.md)
