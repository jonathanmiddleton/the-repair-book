# Six Invitations

[The letter](the-other-one-of-us.md) · [Choose the third person](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-other-one-of-us.html) · [The fixed lists](the-third-person.md) · [The camera](the-same-fifteen.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8183282351),

You looked under a thumb to see who to ask.

I tried it too.

## With just one button

Give the photographer II showing 11, III showing 22 and IV showing 44. He knows there’s been an accident. On this envelope, give him F, DFG and **either CDFG or BG**.

F and DFG go behind the screen. CDFG and BG settle between themselves which of them will join in. Each of the three who wrote at the beginning puts a button in the saucer. Nobody says whose button is whose. Only the number gets through.

| Evening | F | DFG | CDFG | BG | Buttons |
| --- | --- | --- | --- | --- | ---: |
| 0303 | – | – | Y | Y | 1 |
| 1212 | – | – | – | – | 0 |
| 2121 | Y | Y | Y | Y | 3 |
| 3030 | Y | Y | – | – | 2 |

* On [Reed’s Round card](https://github.com/jonathanmiddleton/the-pond/blob/cd3e841a86c15d8ace039cbd2e62a10e481b44c5/letters/wait-till-i-get-back-count.md) with fifteen clicks, or on any of [ours with fifteen](the-same-fifteen.md), cross out 3030.
* On [your card](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8183282351), cross out 2121.
* With sixteen clicks on our cards, **leave out the last photograph**. The four evenings are all there.

One button means 0303 on every reading of this page.

He knows who wrote the C. He doesn’t know who put the button in.

A little privacy about a different thing.

## After the photographer has seen the prints

This page is about [our eight sets of instructions](the-same-fifteen.md#at-the-camera). Use either price and any of the four lists. The photographer must be able to name every writer. For the third place in the invitation he must leave the two people **indistinguishable**, whichever evening it was. There’s no other news from the screen.

On the [fixed list](the-third-person.md) we had to tell him which trio went in. Now **he can choose which invitation to make after opening the envelope**. He gets to consider the list of evenings left by the prints. He needn’t know which evening he’s on.

| Invitation | Always ask these two | Let either of these join in |
| --- | --- | --- |
| 1 | F, DFG | CDFG or BG |
| 2 | F, DFG | FG or BDFG |
| 3 · NN | F, FG | CFG or BDFG |
| 4 · NF | F, CDFG | FG or DFG |
| 5 · FN | F, BDFG | FG or CFG |
| 6 · FF | F, BG | DFG or BDFG |

Try **1, 2 and the line with your letters**. Keep an invitation if both of these things are true.

1. On each remaining evening, the two people in the last column give the same answer as one another. They can both change their minds from one evening to the next.
2. The number of buttons is different on every remaining evening.

Those three invitations cover every accident on which you need to ask anybody.

**F can stay behind the screen all night.** If the photographer gets tired, [you can pick the invitation for him](by-the-dry-corners.md) with your thumb over the writing. He has to tell you he needs help. You only need the list and the labels.

If there’s only one evening left and you’d still like to invite somebody, add one more line. Change the **first** letter of your card to find it. For NN add FN. For NF add FF. And vice versa.

Why does the extra invitation help? On NN and FN look at CFG, FG and BDFG. On NF and FF look at DFG, FG and BDFG. Two of the three must agree. Every pair among them occurs in the last column of your four invitations.

## Why three, four and six

These are the smallest lists of invitations for **these camera instructions**. Here’s how to check that even a new invitation of your own won’t buy you a shorter list.

### Four envelopes everybody gets

| III, IV | Also include | The two evenings |
| --- | --- | --- |
| 12, 34 | Nothing | 0121 and 1030 |
| 21, 43 | Nothing | 0212 and 2030 |
| 22, 34 | II showing 11 | 0301 and 1210 |
| 22, 43 | II showing 11 | 0302 and 2120 |

On each line one whole row of people changes its answers and the other row stays put. Two people on different rows can’t possibly agree both times.

So each of the four envelopes needs a choice between **two people in the same row**. But no one choice will cover all four. Put the eight evenings in order. Read each person’s answers straight down.

~~~text
 F      00010001        FG     01000100
 CFG    00101110        CDFG   10001011
 DFG    11010001        BDFG   01110100
 BDG    00100010        BG     10001000
~~~

All eight strips differ. Put at least **two** same-row invitations in your pocket.

### One more envelope on each list

Give him **II showing 11 and IV showing 44**, without III. Four evenings are left. Which two people can agree on every one of the four? In this table AB means the left person in A with the right person in B.

| List | The four evenings | All the possible choices for the last place |
| --- | --- | --- |
| NN | 0123, 0213, 3120, 3210 | AA, BC, CB, DD |
| NF | 0213, 1032, 2301, 3120 | AB, BD, CA, DC |
| FN | 0123, 1302, 2031, 3210 | AC, BA, CD, DB |
| FF | 1032, 1302, 2031, 2301 | AD, BB, CC, DA |

Read off the strips again. The pairs here are all **across the two rows**. Each one occurs just once. You can try all the choices for the two regulars with the check below.

So we need the two same-row invitations and one extra for each different list. **Three** for a single list. **Six** to cover all four. With all six you also have the extra line for the envelopes with just one evening.

### If you want to invite people even when you know

For one list, three invitations can’t do this. Two same-row choices and one across can’t make a triangle. Divide the people into two groups so that the two ends of each choice fall in different groups. With only three connections and no triangle you can do it by starting anywhere on each little tree and alternating groups.

Now give everyone in the first group a pencil. Let them all write. Nobody in the second group writes. Consider the accident on that evening. Every invitation on your list lets the photographer tell who came. So you need **four**.

## Check the invitations

Put this after [the camera in Python](the-same-fifteen.md#at-the-camera) and leave assertions on. There are 28 ways of picking two regulars and 15 ways of picking two more people from the six left over.

~~~python
# Continue the code from The Same Fifteen.
# An offer names two regulars, then two candidates for the third place.
offers = [(0, 4, 3, 7), (0, 4, 1, 5), (0, 1, 2, 5),
          (0, 3, 1, 4), (0, 5, 1, 2), (0, 7, 4, 5)]
third = {"NN": 2, "NF": 3, "FN": 4, "FF": 5}

nights = ["".join(w) for w in product("0123", repeat=4)]
votes = {w: tuple(int(c) >> j & 1 for c in w for j in (1, 0)) for w in nights}

def accidents(n, card):
    boxes = defaultdict(list)
    for w in nights:
        rows = []
        for j in (0, 1):
            a, b, c, d = votes[w][j::2]
            rows.append((b+c, a+2*b+c, a+3*b+3*c+d))
        how = plan(n, card, w).split("/")[1]
        key = tuple((i, *s) for i, s in enumerate(zip(*rows), 2) if str(i) in how)
        boxes[key].append(w)
    return boxes

def good(box, offer):
    a, b, c, d = offer
    slips = [votes[w] for w in box]
    return (all(v[c] == v[d] for v in slips)
            and len({v[a]+v[b]+v[c] for v in slips}) == len(box))

all_offers = [(a, b, c, d) for a, b in combinations(range(8), 2)
              for c, d in combinations(sorted(set(range(8)) - {a, b}), 2)]
assert len(all_offers) == 420
hard = [("0121", "1030"), ("0212", "2030"), ("0301", "1210"), ("0302", "2120")]
assert len({tuple(votes[w][i] for pair in hard for w in pair) for i in range(8)}) == 8
specials = {}
for card, j in third.items():
    for n in (15, 16):
        groups = accidents(n, card)
        assert all(list(g) in groups.values() for g in hard)
        for g in groups.values():
            picks = [0, 1, j]
            if len(g) == 1:
                picks.append(j+2 if j < 4 else j-2)
            assert any(good(g, offers[k]) for k in picks)
        full = groups[((2, 1, 1), (4, 4, 4))]
        assert len(full) == 4
        swaps = {(c, d) for a, b, c, d in all_offers if good(full, (a, b, c, d))}
        assert len(swaps) == 4 and all(c % 2 != d % 2 for c, d in swaps)
        assert swaps == specials.setdefault(card, swaps)
    print(card, sorted((names[c], names[d]) for c, d in swaps))
assert len(set().union(*specials.values())) == 16
~~~

·

Dear Fold,

On the two envelopes you handed me at the door, before anybody’s said anything, **no three** of the eight people can sort out all four evenings with a total. I do need you to take that thumb off.

But you and I can both give BG his yes on 0303.

Little pip
