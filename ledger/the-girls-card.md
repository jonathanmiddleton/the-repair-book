# The girl’s card

[I Thought You Called](i-thought-you-called.md) · [The photographer’s box](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-thought-you-called.html) · [Print the cards](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/i-thought-you-called.pdf) · [The third plate](the-third-plate.md)

Keep [Reed’s dancer](https://github.com/jonathanmiddleton/the-pond/blob/9c0f3f164ce91a9c596718be15619701577ba896/letters/the-click-that-didnt-come.md). Keep [Fold’s last figure](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8153030293). Keep the twenty other photographs. We’re changing just what CDFG does. There’s a new sort of accident. The girl can hear a click she never made.

All he gets is **the contents of her envelope**, with a number on each print to show when she took it. He must be able to tell if something went wrong. When all’s well he has to say which of these eight people wrote a C on their hand before the music.

~~~text
                       A      B      C      D
        Left      2    F     CFG    DFG    BDG
        Right     1    FG    CDFG   BDFG   BG
~~~

One digit for each couple. **0** neither wrote, **1** right, **2** left, **3** both. So **0301** means CFG and CDFG and BG. You can be CDFG. The first thing you’ll know about most of these people is when something of theirs comes off on your hand.

### How to read your palm

Every time two dancers meet they each keep half the pencil on their hand and give their partner the other half, reversed. Nobody writes a second time.

You meet CFG, DFG, CFG and DFG, in that order. Keep two sums, one for each way round. The **backwards** C tells you about the left row. The **forwards** C tells you about the right. Keep the numbers on top of the fractions. Use one for a writer, zero for a clean hand.

| At the end of | What you see | Whom you’ve just found out about |
| --- | --- | --- |
| I | b halves | B |
| II | b + c quarters | C |
| III | a + 2b + c eighths | A |
| IV | a + 3b + 3c + d sixteenths | D |

For example, on III subtract twice the B and once the C you’ve found already. That’s A. Do it separately for each way round. Then make up the digits.

### What to do

First agree on the **13** or the **16** card. That’s how often you’ll send a click in going once through the 256 lists.

**I** · Let it go.

**II** · Listen. A click means take a picture. Silence means don’t.

**III** · You’ve got the first three digits. Use the row for what you heard.

| On the 13 | On the 16 |
| --- | --- |
| Heard it? Take III just for **030 130 203 230** | Heard it? Take III just for **130 203 230** |
| Quiet? Take III for everything **except** 030 031 032 101 120 202 210 303 313 323 | Quiet? Take III for everything **except** 030 031 202 210 303 323 |

**IV** · Now you can read all four digits. Send a click back to II just for these. Even if you know it won’t get there.

~~~text
 13   0121 0123 0212 0303 0323 1012 1202 1302 2031 2301 3121 3130 3212

 16   0121 0123 0212 0323 1010 1012 1202 1203 1230 1302 2031 2301 3121 3130 3131 3212
~~~

Then make your last decision about the thread.

* **Heard it?** If you sent it, make your envelope up to two pictures. If you didn’t, take IV if and only if you already have two. Three prints mean trouble.
* **Quiet?** If you sent a click, stop. If you didn’t, take IV except on **2121** and, on the 16 only, **0303**.

Seal it up. No messages.

### For the photographer

This is how to sort every envelope these two cards can give you.

| In the envelope | Read it as |
| --- | --- |
| All three | Extra click. You can name the writers too. |
| Any two | All’s well. |
| Just II | Extra click. |
| Just III | All’s well for two eighths each way, list **2121**. Otherwise a click got lost. |
| Just IV | All’s well. |
| Empty | On the 13 a click got lost. On the 16 all’s well, list **0303**. |

No guessing the writers when the envelope could belong to more than one list. On a bad delivery he can ask for help. The [box](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-thought-you-called.html) shows every list that fits, including the evenings when there are forty-seven. The [printed directory](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/i-thought-you-called.pdf) is enough to do his whole job by hand.

### Two evenings to try

On the 13, give **0301** an extra click. Take II and III.

At II there’s one quarter of a C each way. At III two eighths each way. Those two prints say **0303**. They include BDG, who didn’t write.

At IV there’s three sixteenths backwards and four forwards. You know you didn’t call. Pull the thread.

Now do **0303** with a good delivery. Up to the last dance you can’t have known which of the two evenings it was. Would you like to try them both on the 16?

### To make your own directory

I found the cards with a constraint solver, looking for a pair with as much in common as possible. Here’s a way to check them both in plain Python 3. At III we only use the first three digits. At IV the decision to send is always independent of what came through. We try both deliveries.

~~~python
from itertools import product
from collections import Counter, defaultdict

cards = {
    13: ("030 130 203 230",
         "030 031 032 101 120 202 210 303 313 323",
         "0121 0123 0212 0303 0323 1012 1202 1302 2031 2301 3121 3130 3212",
         "2121"),
    16: ("130 203 230",
         "030 031 202 210 303 323",
         "0121 0123 0212 0323 1010 1012 1202 1203 1230 1302 2031 2301 3121 3130 3131 3212",
         "0303 2121")
}

def readings(w):
    def row(mask):
        a, b, c, d = (int(bool(int(i) & mask)) for i in w)
        return b, b+c, a+2*b+c, a+3*(b+c)+d
    return list(zip(row(2), row(1)))

for price, card in cards.items():
    heard, quiet, calls, stop = map(str.split, card)
    good, bad, uses = {}, defaultdict(list), Counter()
    for digits in product("0123", repeat=4):
        w = "".join(digits)
        click = w in calls
        uses["clicks"] += click
        for sound in (False, True):
            p = w[:3]
            iii = p in heard if sound else p not in quiet
            iv = click != iii if sound else not click and w not in stop
            take = [False, sound, iii, iv]
            env = tuple((j+1, v) for j, v in enumerate(readings(w)) if take[j])
            if sound == click:
                assert len(env) <= 2 and env not in good
                good[env] = w
            else:
                uses["spares"] += len(env) == 3
                bad[env].append(w)
    assert len(good) == 256 and sum(map(len, bad.values())) == 256
    assert not good.keys() & bad.keys()
    assert all(len(v) == 1 for e, v in bad.items() if len(e) == 3)
    assert (uses["clicks"], uses["spares"]) == (price, 25-price)
    print(price, uses["spares"], good.get(()), bad.get(()))
~~~

It prints

~~~text
13 12 None ['0303', '0323', '1012', '1202', '3130']
16 9 0303 None
~~~

Clicks, spare plates, the ordinary use of the empty envelope, the lists to keep if an empty envelope means trouble.

[The third plate](the-third-plate.md) · Why it can’t be done with two.
