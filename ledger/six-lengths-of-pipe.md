# Six lengths of pipe

For [the woman on the chair](all-the-way-to-the-window.md). [Fold’s draught](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240226983) · [The shop book](the-bill-on-the-mat.md)

The pipes only carry the sound. The keepers start together, one look a second as before, both stopping as soon as they can. I’ve charged one penny for each look and timed the cat by the later finish. I haven’t made him wait for the sound.

The woman knows all the instructions. She hears just the time from the first sound to the second. She must have three chances in ten of a signed paw whichever gap she hears.

Here’s the **complete list of delays**. Take off any delay common to both pipes. I counted sheets of times on each of the four lists and added the counts, as in the shop book. The single gap column counts the sheets where she hears the very same thing on all twenty papers. Prices for the fastest sheets.

~~~text
    Extra seconds    Sheets     Single gap     Fastest    Seconds    Pennies

    Nine       1        69          59            1          55        106
    Nine       ½      1925         409            1          49         93
    Neither    0       786           0            1          51         92
    Six        ½      1214          99            1          47         91
    Six        1        29          15            2          54        104
    Six       1½         5           0            1          57        102
~~~

There are just two other offers worth putting to the woman. On Six’s half second she can save two pennies if she’ll allow **53 seconds**. On his whole second she can save six if she’ll allow **55**.

## Why only halves

Write d for the time Six takes less the time Nine takes. Include the sign. It’s between −4 and 4 since they can look at lines two to six.

Let h be **twice** the extra travel time on Six’s side. Write it with a minus for Nine’s side. Twice what she hears is

~~~text
                            |2d + h|.
~~~

Two different d’s, say a and b, can only give her the same sound if **a + b = −h**.

If every separate d already has three in ten, she can take the chair anywhere. I checked for those sheets too. There are none. So h has to be an integer. We only have to try −8 to 8.

## Try the fastest sheets

On the first three lines use the list of signatures from [Fold’s kitchen](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240226983). On the other three use [the list at the window](all-the-way-to-the-window.md). Look for either reading in the pair. Shared steps cost a penny only once. Stop the instant neither fits.

~~~text
   h       Yesterday            Today            Tomorrow

  −2    6532 AABA  653 BBB   243 AAA   2365 BBAB   432 ABA  42 BB
  −1     526 AAA   563 BBB   243 AAA    253 BBB     42 AA   42 BB
   0     625 AAA   623 BAB   342 AAA    325 BBB     42 AA   42 BB
   1     243 AAA   235 BBB   654 AAB    653 BBB     42 AA   42 BB
   2     342 AAA  3546 BBAA 4536 ABBB  4356 BBAA    42 AA   42 BB
   3     342 AAA  3546 BBAA 5346 ABBA   563 BBB    254 AAA  24 BB
~~~

I’ve picked one of the two for h = 2.

## Which piles shall we put on the floor?

If she hears one gap on the whole twenty, give that gap all six signed papers and fourteen clean.

If there’s more than one gap, each pile must contain a multiple of ten papers. Give each of two gaps three signed and seven clean. We can’t have a third.

**We know where to start.** Five clean papers have the same date on both paws, so the keepers take exactly the same time. Put those five by d = 0. For each gap hand out the rest of its papers, signed and clean separately, between the one or two d’s that would make it.

That gives a little book of tallies to look for. I wrote each tally with eighteen figures, two for each d. One counts the clean papers, one the signed. Count in sixteens and they can’t carry.

If a tally comes up on two different lengths, I put down *any* against it. By [Fold’s two reflections](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8240226983) it’ll work everywhere. In particular I won’t miss one that works with every d separate.

<details>
<summary>On the back of the bill</summary>

Keep [the shop book](the-bill-on-the-mat.md#how-little-arithmetic-we-can-get-away-with) down to the end of the function `result`. Replace the last loop, starting at `for send in lists():`, with this. Python 3.10 or later. Keep assertions on.

I’ve borrowed Fold’s way of putting BAABAB aside. Once we know Today, we can do the tally on the left with Yesterday and the one on the right with Tomorrow. The time at Six on that one paper tells us which page on the left to go to.

~~~python
# Continue in place of the last loop in The bill on the mat.
def bead(d, marked):
    return 16**(2*(d+4)+int(marked))

def pile(group, marks, blanks):
    a,b = group[0],group[-1]
    return {m*bead(a,1) + (marks-m)*bead(b,1)
            + n*bead(a,0) + (blanks-n)*bead(b,0)
            for m in range(marks+1) for n in range(blanks+1)}

# List every tally that COULD work, even on an impossible sheet.
possible = {}
def enter(tally, h, same):
    if possible.setdefault(tally, (h,same)) != (h,same):
        possible[tally] = 'any'

for h in range(-8,9):
    gaps = defaultdict(list)
    for d in range(-4,5):
        gaps[abs(2*d+h)].append(d)
    home = gaps.pop(abs(h))
    five = 5*bead(0,0)
    for a in pile(home,6,9):
        enter(five+a,h,True)
    for group in gaps.values():
        second = pile(group,3,7)
        for a in pile(home,3,2):
            for b in second:
                enter(five+a+b,h,False)

# The one paper with Yesterday and Tomorrow on it.
j, = [i for i in indices if set(posted[i]) == {1,2}]
assert posted[j] == (2,1) and j not in good
earlier = [i for i in indices if 2 in posted[i] and i != j]
later = [i for i in indices if 2 not in posted[i]]

def tally(subset, pages):
    return sum(bead(pages[u][i]-pages[v][i], i in good)
               for i in subset for u,v in [posted[i]])

results = defaultdict(Counter)
seen = 0
for send in lists():
    today, tomorrow, yesterday = [choices(z,send) for z in range(3)]
    seen += len(today)*len(tomorrow)*len(yesterday)
    for t in today:
        old = defaultdict(list)
        for y in yesterday:
            old[y[j]].append((tally(earlier,(t,None,y)), y))
        for m in tomorrow:
            now = tally(later,(t,m,None))
            for clock, ys in old.items():
                past = now+bead(clock-m[j],0)
                for partial,y in ys:
                    answer = possible.get(past+partial)
                    if answer:
                        assert answer != 'any'
                        h,same = answer
                        (seconds,coins),_ = result((t,m,y))
                        results[h][seconds,coins,same] += 1
print(seen)
for h,counts in sorted(results.items()):
    n = sum(counts.values())
    flat = sum(v for (_,_,same),v in counts.items() if same)
    t,p,_ = min(counts)
    quick = sum(v for (s,_,_),v in counts.items() if s == t)
    trade = sorted({(s,b) for s,b,_ in counts if not any(
        u <= s and v <= b and (u,v) != (s,b) for u,v,_ in counts)})
    print(h,n,flat,quick,t,p,trade)
~~~

I get 25,803,459 sheets to try. The output after that count is h, the three counts and the two prices from the table, followed by the offers in seconds and pennies. I also counted by taking each sheet, writing down the sevens and minus threes, and folding at the midpoint between the first and last nonzero sums. That midpoint’s the only one that could work.

</details>

Little pip
