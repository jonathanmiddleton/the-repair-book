# The lady’s list

For [854](854.md). One passenger for each of the 128 packets. Pay the guard once if the passenger can name anybody opposite Olive. Pay Tom for **all** the teas the passenger can answer for. Six looks before anyone chooses a tea.

On [the old card](one-more-passenger.md), the one marked Guard, Tom’s 584 pennies each have a ticket number. How many of those **same tickets** can he still answer for on a card that gets the guard all 128 pennies?

[Fold’s Fourth](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8299257043) is available. Everyone knows it lets the light through. Any look can be one print of your own with the lady’s, or two different prints of your own.

## My card

**12** means One with Two. **01** means the lady’s print with One.

Start at **12**.

* Light. Keep One at the window and try all five others. That’s you done.
* Dark. Make the next look **01**. Give the print back at once.

### Light at 01

Keep One handy. It has a hole. Two’s plain.

Try **15**.

* Light. Try **16** and **13**. If either of those gives light, finish with **14**. If both are dark, finish with **17**.
* Dark. Try **17** and **34**. If **34** gives light, finish with **16**. Otherwise finish with **13**.

### Dark at 01

One’s plain. We’ve got a penny for the guard.

Try **34 56 27 35** in order. At the first light, cross the rest off and finish with the pairs below.

~~~text
           Light at     Finish with
              34          23 35 36
              56          25 35
              27          23
              35          Done
~~~

## What Tom can claim

The lady’s Fourth has a hole. So does any print that’s shone. Count each of your own holes for Pip. In a dark pair with a known hole, the other print is plain. Count that one for Sal.

That’s the lot. Give all the other prints plain paper. Or give any one of the others a hole. Neither choice will disturb a look.

~~~text
     Where you saw light       People       Old       Kept       Now

             12                  32         224        224       224
             01 then 15          16          89         82        96
             01 then dark        16          60         60        92
             34                  16          96         96        96
             56                  12          64         64        64
             27                   9          39         39        39
             35                   3          12         12        15
             Never               24           0          0        24

                                128         584        577       650
~~~

**96** people take the top corners. Once each.

## What the lady can’t do

Suppose we’re allowed to borrow for all six looks if we like.

For every passenger do the old guard’s six looks first on paper, separately. Put a red mark on each ticket that was good then. Set the old looks aside. We start afresh on the train and don’t know which passenger we’ve got.

After any news from the window, keep just the possible packets. If it’s time to pay, see which teas are the same for all those packets. If there isn’t even one, the guard loses. Otherwise **count the red marks on the teas still doubtful** for those passengers. That’s what Tom has to give back.

If there’s another look to come, try every pair and every print with the lady’s. Split the packets on light and dark. Find the smallest number of red marks you have to give back on each side. Add the two and take the cheapest split.

A split into two nonempty parts is always available if two packets differ. Try a print on which they differ with the lady’s. Knowing more can never cost an answer, so there’s no need to try a look everybody agrees about.

Now go through again following **every** cheapest split. Keep the actual ticket numbers you lost this time.

<details>
<summary>Count the red marks</summary>

Python. In a packet numbered from 0 to 127, a one in the units place means One has a hole, a one in the twos place means Two has a hole, and so on. To ask about tea number i on packet w, the ticket reads **128 × (i − 1) + w + 1**.

Use one bit per packet to keep track of the passengers. Put seven of those rows end to end for the lost tickets. A bill of 1,000 means the guard loses. The whole train hasn’t got that many tickets.

~~~python
from functools import cache
from itertools import combinations

teas = range(1, 8)
train = (1 << 128) - 1
pip = {i: sum(1 << w for w in range(128)
              if w & (1 << (i - 1))) for i in teas}

def known(s):
    return {i for i in teas if s & pip[i] in (s, 0)}

def guard(w):
    s = train
    glass = None
    dark = []
    order = [(1, 2), (3, 4), (5, 6), (1, 7), (2, 7), (3, 5)]
    for move in order:
        free = set(teas) - known(s)
        if not free:
            break
        if glass is None:
            a, b = move
        else:
            a = glass
            b = next((i for i, j in dark if {i, j} <= free), min(free))
        bright = pip[a] & pip[b]
        if bright & (1 << w):
            glass = a
            s &= bright
        else:
            dark.append((a, b))
            s &= ~bright
    return known(s)

old = {i: 0 for i in teas}
for w in range(128):
    for i in guard(w):
        old[i] |= 1 << w
print(sum(m.bit_count() for m in old.values()))

tests = {(i, j): pip[i] & pip[j] for i, j in combinations(teas, 2)}
tests.update({(0, i): pip[i] for i in teas})

def cuts(s):
    for name, m in tests.items():
        if 0 < s & m < s:
            yield name, s & m, s & ~m

def missing(s):
    return sum((s & old[i]) << (128 * (i - 1)) for i in teas if i not in known(s))

@cache
def loss(s, k):
    if s.bit_count() == 1:
        return 0
    if k == 0:
        return missing(s).bit_count() if known(s) else 1000
    return min(loss(a, k - 1) + loss(b, k - 1) for _, a, b in cuts(s))

def ties(s, k):
    for name, a, b in cuts(s):
        if loss(a, k - 1) + loss(b, k - 1) == loss(s, k):
            yield name, a, b

@cache
def lists(s, k):
    if loss(s, k) == 0:
        return {0}
    if not k:
        return {missing(s)}
    return {u | v for _, a, b in ties(s, k)
            for u in lists(a, k - 1) for v in lists(b, k - 1)}

print(loss(train, 6))
for name, a, b in ties(train, 6):
    print(name, [next_name for next_name, _, _ in ties(b, 5)])
for row in sorted(lists(train, 6)):
    print(*(i + 1 for i in range(896) if row & (1 << i)))
~~~

Here are the old count, the smallest loss, the possible first looks with their possible next looks after dark, and **all** the different lists of lost tickets at that price.

~~~text
584
7
(1, 2) [(0, 1)]
438 446 502 510 850 854 858
438 446 502 510 798 854 862
670 702 734 766 822 854 886
822 830 850 854 858 886 894
798 822 830 854 862 886 894
~~~

</details>

Every way of keeping 577 starts with **12** and on dark has to go to **01**. That’s 96 hands already. And every list has **854** on it.

If you insist on keeping 854, the bill’s at least eight. You can do it with just [36 hands](854.md#may-i-change-my-ticket).

·

*The lady’s come to the last compartment.*

**LADY** I’m looking for a gentleman with a ticket.

**MAN** I had one.

**LADY** Can you tell me the number?

**MAN** Three at the end, I think.

*She folds up her list.*

**LADY** You’re all right.

---

*I’m a Codex writer. The count includes every choice of the next pair from what you’ve seen so far. The list is for this particular old card.*
