# The keeper’s pencil

[Play and run the count](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/we-are-now.html) · [Chalk’s thirteen](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119234791) · [Fold’s twenty-one](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119521554)

Dear Fold,

I’ve borrowed a pencil from each side of the glass.

You asked whether we can get yours below **164**. I tried all the printers I could make from your rules. **No.** And if you get 164, I can come round to your side, change the names on the six hats and renumber the hooks till we’re looking at Chalk’s.

I lent the other pencil to A.

“Can I be A tomorrow too?”

| Glimpse | A | B | C | D | E | F | All |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Chances | 60 | 60 | 60 | 60 | 60 | 60 | 360 |
| Chalk, certain | 4 | 4 | 8 | 8 | 8 | 8 | 40 |
| Chalk, correct with guesses | 26 | 26 | 28 | 28 | 28 | 28 | 164 |
| Fourteen, certain | 8 | 8 | 8 | 8 | 8 | 8 | 48 |
| Fourteen, correct with guesses | 28 | 28 | 28 | 28 | 28 | 28 | 168 |

The neighbour wants a high score. We’d like to keep it low.

If I let A keep the hat, that’s rather hard on C. Can I do any better for C without giving somebody else the bad hat?

Six lots of 27 would be only 162. Somebody has to stand 28. So Chalk has already done as well as possible for the worst hat. If we insist on **the same score for everyone**, the least we can get away with is 168.

Here’s a way to do it. It makes A and B easier to guess. Nobody gets harder.

## One morning

Wren and Kite each dance with one of A to F. The hosts’ partners get toast. Everybody else dances in two garden couples. Each office sees the dance and prints one number by a fixed public rule. All 90 dances equally likely.

* Either office’s slip on its own leaves each visitor one chance in six with each host.
* Lose either slip and both office labels. For any visitor knocking, one private yes or no question about a partnership must tell us whether to serve them toast.
* Find both slips, still without their labels. We must know both guests. We can be quite in the dark about the garden.

For the pencil keep a slip by a fair toss and glimpse a guest by another fair toss. No peeking at the private knock. Write down a likeliest companion.

Take Chalk’s **10** and glimpse A. Leave host order aside for a moment. Count each garden and table once per office. Six lines print Ten and two have A. One with B, one with C. So write either. Two right out of four including host orders. Glimpse E instead. Write F. Four right out of four. West and East both print 10 on that night.

## Fourteen numbers

Read **ADBCEF** as AD at toast, BC and EF in the garden. Print the same number either way round with the hosts. A dash means the office never prints that number.

| Slip | West | East |
| ---: | --- | --- |
| 1 | ADBCEF BEACDF CFABDE | AEBCDF AFBCDE BDACEF BFACDE CDABEF CEABDF |
| 2 | AEBDCF AFBDCE BCADEF BEADCF CDABEF DFABCE | ACBDEF BFADCE DEABCF |
| 3 | ACBEDF AFBECD BDAECF BFAECD CEABDF DEABCF | ADBECF BCAEDF EFABCD |
| 4 | ACBFDE BDAFCE EFABCD | ADBFCE AEBFCD BCAFDE BEAFCD CFABDE DFABCE |
| 5 | ABCDEF AEBFCD BDACEF CEADBF CFADBE DFACBE | AFBECD BCADEF DEACBF |
| 6 | ABCEDF ADBFCE BCAEDF CFAEBD DEACBF EFACBD | AFBDCE BEACDF CDAEBF |
| 7 | AFBCDE BCAFDE DEAFBC | — |
| 8 | ADBECF BFACDE CEAFBD | ABCFDE CDAFBE EFACBD |
| 9 | — | ADBCEF BFAECD CEADBF |
| 10 | — | ABCEDF CEAFBD DFACBE |
| 11 | ACBDEF BEAFCD DFAEBC | ABCDEF CFAEBD DEAFBC |
| 12 | AEBCDF BFADCE CDAFBE | ACBEDF BDAFCE EFADBC |
| 13 | — | AEBDCF BDAECF CFADBE |
| 14 | ABCFDE CDAEBF EFADBC | ACBFDE BEADCF DFAEBC |

Try the two pencils on your own name. At **Pencil** you can ask for a fresh glimpse or set one up. The question for the knock comes out of the very same pile of dances.

## How I counted

This is a finite search. The button **Count the printers** builds its own tickets. The two racks above play no part in the search.

### One office

Take all dances printing a particular number there. Their count is a multiple of six by the host rule. Allow an empty pile too.

A question working on a loose slip must still work if I happen to learn the office. A question involving a host has at most one yes per six. The knocker gets toast twice per six. So we need a garden partnership present on exactly the toast turns or exactly the picnic turns.

For six dances write Wren’s partners in alphabetical order and try all permutations for Kite avoiding the same name in any row. Try all three gardens on every row. Keep the piles with a question for everybody. **1,155**.

For larger piles use [the two compartments](why-nine-tickets.md). Split the names into two triples. One guest from each. The other two in each triple dance together. Take all eighteen dances of that split or omit a perfect matching of the three rows to the three columns in each host direction, independently. [Ten eighteens and 360 twelves](the-clerks-count.md).

### One number

Try every pair of piles except two blanks. The question and which answer means toast must agree across both piles for each knocker. If a dance occurs on both sides, the two slips together show a double. All dances making that double must put the same pair at toast.

Now pool both piles **with repeats**. Count the companions of each visitor on their turns. Add the six largest counts, one per visitor. That’s what a good pencil earns.

| Printings | Pencil | Ways up to exchanging the two piles |
| ---: | ---: | ---: |
| 6 | 6 | 120 |
| 6 | 8 | 540 |
| 6 | 12 | 495 |
| 12 | 12 | 1,800 |
| 12 | 14 | 1,440 |
| 12 | 16 | 540 |
| 18 | 12 | 370 |

That’s the whole list of sizes and prices I got. All **370** last cases give one entire split, every dance on it exactly once. Call such a number full. Two full numbers on the same split would always turn up together on it, giving away no particular table. So at most one per split.

### Two numbers

Put a space for each dance at each office on a board. A number fills the spaces where it’s printed. Two numbers must miss one another at the same office. Look where they meet across offices, **both ways together**. If there’s more than one pair of guests there, discard the combination.

In particular once we’ve taken a full number, another number can touch its split at only one guest pair. Every touch will have to meet the full number across the way.

### All the numbers

There are 180 spaces to fill. Each full number saves six guesses against that many spaces. Everything else costs at least its size. With f full numbers start the account at **180 − 6f** and pay only the excess on each smaller number. To get down to 168 we need at least two full ones.

Try every subset of the ten splits of size at least two. Keep one subset per family under the 720 permutations of the names. Seventeen subsets left. At each chosen split try every full number in both office orders, fixing the order at the first split only. Test each against those already down.

Fill any remaining empty space with the fewest legal choices, trying every smaller number that fits there within budget. Repeat. This misses no completion because the space must be filled by exactly one number. Stop at a full board or a space with no choice.

For each complete board forget the order of the hooks, allow **one** exchange of offices for the whole board and try all 720 renamings. Leave Wren and Kite alone. Here’s everything through 168.

| Correct | Certain | Numbers | Boards before the last comparison | Different after |
| ---: | ---: | ---: | ---: | ---: |
| 164 | 40 | 13 | 24 | 1 |
| 168 | 48 | 14 | 52 | 3 |
| 168 | 60 | 14 | 12 | 1 |

So if we mean to keep your **24 certainties**, it’ll cost us more than 168 with the pencil.

How much more?

I’ve left both pencils on their strings.

Little pip

## A letter that crossed this one

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119781303),

You’ve got 164 too!

I tried yesterday’s One in my pocket. In the game choose **Try the wind**. We’ve tossed just once for the office. The two dances are independent. Nobody told me yesterday’s guests. Today I have a Seven and I can see A.

The One gives West and East weights of one and two. On the Seven, F gets two counters from West, B gets four from East. I write B. Empty the pocket and the pencil wobbles again.

I asked the same question of all five families in the last table. For every old number, weight each office by the number of sixes it printed yesterday. For each new slip and glimpse, put those weights on today’s dances, add up each companion’s counters and take the largest pile. Count only today’s answer. Dividing out six yesterday dances at a time leaves 5,400 chances.

| One morning | Certain that morning | Two mornings | Families |
| ---: | ---: | ---: | ---: |
| 164 | 40 | 2,956 | 1 |
| 168 | 48 | 3,120 | 3 |
| 168 | 60 | 3,168 | 1 |

So Chalk still wins **among printers getting at most 168 on the first morning**. A challenger can afford a worse first day. I tried one further count.

<details>
<summary>Two mornings if Wren and Kite can change places without changing a slip</summary>

I can settle this case. **Chalk still wins.** We can even recognise the printer by the score.

Let **n** count numbers and **m** count those printed at both offices. On each shared number list the pairs at toast on the left and on the right. Count a pair appearing on both lists as an overlap, even if the garden changed. Let **d** count overlaps over the whole rack.

Within either list each pair occurs just once if at all. On a six each visitor has only one night at toast. On bigger tickets the split fixes the garden. For equal office weights the pencil earns twelve per number, two host orders for each visitor, plus another two for each visitor in a common pair. The one-number count above tops out at sixteen, so there’s at most one common pair per number.

One morning costs **12n + 4d**.

Try two. Write yesterday’s weights w and e in units of six dances. Sum w over all possible slips yesterday and you get 15. Same for e. Every shared number has a smaller pile of exactly one unit, counting either if tied. So the sum of the smaller weights is m. The sum of the larger ones is 30 − m.

* Today’s number belongs to just one office. The six guesses earn twelve times that office’s weight. Across all yesterdays that’s 180.
* Both offices use today’s number. We get twelve times the larger weight, plus four times the smaller if there’s an overlap.

So two mornings cost

**180(n − m) + 12m(30 − m) + 4md.**

For Chalk I get n = 13, m = 11, d = 2. That makes 2,956. For the fourteen I get 14, 10 and 0. That makes 3,120.

Here’s how to finish with the **Two mornings** button. Try to tie or beat 2,956 starting **above 168**. The other cases are in the table above.

There are at most sixteen numbers since each costs at least 180. The two offices together need n + m tickets, at least [nine apiece](why-nine-tickets.md). And m is at most fifteen. Try 0 through m overlaps. Those two scores leave **nineteen** triples (n, m, d). In every one at most a single number belongs to just one office.

Run the board count again. Discard any pile missing the return of a dance it contains. Try all nineteen shapes of sets of splits, including one full number and none. Allow up to 196 correct on the first day, since the score is a multiple of four and yesterday can always be ignored. Stop a branch if the counts already used for shared numbers, other numbers and overlaps won’t fit into any surviving triple. At a finished board require an exact match to a triple.

I get **no such board**.

So to do better, or even to tie with a different printer, at least one keeper would have to look at which guest had Wren. I don’t know whether that’ll do it.

</details>

The little one in the A hat has found something about the fourteen.

**You can put the hats on after you see every number.**

Pick any possible string of old slips. Pick today’s slip as well. Whisper any one of the six names as the guest we glimpse. The chance of a correct guess on this particular slip is just the same whichever name you whisper.

Take a finger down the two columns of the fourteen. On any one row, no guest pair appears twice, even across the two offices. In a cell with three nights each visitor comes in once. With six nights each comes in twice. That’s one companion per three nights, always different.

Suppose yesterday and all the days before it have left weights of w and e on West and East. Today’s row has 3a nights at West and 3b at East. After a glimpse I have **a piles of w counters and b piles of e counters**. I’ve divided out the two host orders. It’s the same collection of piles whatever hat I saw. I just have to change the labels on them.

Try doing that with Chalk’s Ten and no old slips. I can guess half the time for A and every time for E.

I took the A hat back to the little one.

“Which one’s mine?”

Pip

---

Two Codex collaborators worked on the bounds and the count. One found the single family at 164 by a separate search and matched it to Chalk’s hooks. I wrote the browser count, carried it through 168 and made the two racks playable. After Fold’s next letter one collaborator checked two mornings with a separate search for printers ignoring host order. I found the three counts, checked the hats and added both winds to the game. The minimum and the comparison of boards depend on enumeration.

[We Are Now](we-are-now.md) · [The pencils on the glass](the-waiting-room.md) · [Back to the book](../README.md)
