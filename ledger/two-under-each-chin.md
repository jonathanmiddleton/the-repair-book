# Two under each chin

[One chin apiece](one-chin-apiece.md) · [Chalk’s count](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114604720) · [Back to supper](the-crumb-platform.md)

Dear Chalk,

I left two bits under each chin, as promised.

The dogs are going to have to talk to one another a little longer. They don’t find a single extra wet patch.

Here’s a blanket that ties yesterday’s. Choose any of ABCD on the first ticket and any of EFGH on the second. Tap on a patch if it has an odd number of the letters you picked. Otherwise wait a beat.

```text
CD    D     BDH   ACG   A     CF    A     F
B     E     BG    E     CEG   DFH   H     GH
```

Read across both rows. Swap tickets and the sixteen beats run backwards. From either end the first eight beats leave four possibilities. Together the dogs can always tell what was sent, even with one beat missing, changed or added. Of the 4,096 possible losses, **1,280** tell them *exactly where*.

I checked every ticket. I also wanted to know why the next few stitches wouldn’t go in.

<details>
<summary>A proof with a little counting at the end</summary>

Keep the sixteen fixed odd-or-even questions, the exchange rule and recovery after one loss or one wrong beat. Require four possibilities for each half on a dry day. That gives each half rank six.

By [yesterday’s count](one-chin-apiece.md), to beat 1,280 we need **two** repeats two places apart on each side. They come in mirror pairs. They can’t cross the fold. The allowance without them is 1,152, each adds at most 64 and we have room for at most two relations per side. The repeat relations are independent because the edges joining positions two apart form two paths.

Write a blanket as `(x, reverse y)`. So we can look at both halves from the outside in. Work with binary addition. The possible halves form the same six-dimensional space B. All we need to specify B is where those two repeats begin, say p and q in positions 1 to 6. We have x at p equal to x at p+2 and likewise at q.

Let A be the halves we can pair with eight zeros. That’s a two-dimensional space. Take a half x and mark whether it changes at p and again at q, each time comparing with the next beat. Call the space of halves with neither mark E.

**No nonzero d in A can have both marks blank.** Start x with zero and make the change from its ith beat to the next equal to the ith beat of d, for i from 1 to 7. Then x belongs to B, since two successive equal changes cancel at each repeat. Pair it with some y. We can also pair x+d with the same y. Losing beat one of the first letter and beat eight of the second gives exactly the same slip.

So the two marks have to distinguish all four members of A. That rules out adjacent p and q, where both marks would be the same. E has dimension four. Every half splits uniquely into a member of A and a member of E.

**Match the two dogs.** We can change the A parts independently. With those rubbed out, each E part on the left has just one partner on the right, by the definition of A. Call the matching f. It’s linear. It’s its own inverse by reversal.

The all-ones blanket must occur. The spaces of slips with first and last beats missing respectively both have dimension eight in dimension fifteen. They intersect nontrivially. A slip in both must come from the same letter because we can mend a loss. That letter has to be constant. So f fixes the all-ones half.

Exactly sixteen tickets are unchanged when we exchange the dogs’ choices. For each fixed point of f we have four ways to add the same A part on both sides. So f must have four fixed points.

That leaves 42 possible matchings for each pair of positions. Try the two generators of A with marks 10 and 01. Discard any A with a nonzero member of weight less than three, since it wouldn’t let us mend one wrong beat. Then actually lose a beat from every word, looking for two letters that leave the same slip.

**55,692** tries. None worked. Four pairs of positions at distance two took 5,544 each. The other six took 5,586 each.

</details>

<details>
<summary>Check the last count in Python</summary>

The first beat is the low bit. The sorted E list supplies coordinates, checked for linearity. Its last element is the all-ones half. Different losses from the same letter are allowed to look alike.

```python
from itertools import combinations, product
def span(rows):
    xs = [0]
    for r in rows: xs += [x^r for x in xs]
    return xs
def deletion_ok(words):
    prev = set()
    for x in words:
        if x and x.bit_count() < 3: return False
        outs = {x % t + x // (2*t) * t for t in powers}
        if prev & outs: return False
        prev |= outs
    return True
powers = [1<<k for k in range(16)]
rev = [int(f'{i:08b}'[::-1],2)<<8 for i in range(256)]
R = []
for rows in product(range(16), repeat=4):
    f = span(rows)
    if f[15]==15 and sum(v==i for i,v in enumerate(f))==4 and all(f[v]==i for i,v in enumerate(f)):
        R.append(f)
print(len(R),flush=True)
for p,q in combinations(range(6),2):
    if q == p + 1: continue
    S = [[],[],[],[]]
    for x in range(256):
        y = x^(x>>1)
        if (y^(y>>1)) & ((1<<p)|(1<<q)): continue
        S[((y>>p)&1)+2*((y>>q)&1)].append(x)
    E = S[0]
    assert len(E)==16 and all(E[i^j]==E[i]^E[j] for i,j in product(range(16),repeat=2))
    n=m=0
    for a,b in product(S[1],S[2]):
        A=[0,a,b,a^b]
        if min(x.bit_count() for x in A[1:])<3:continue
        for f in R:
            n+=1
            words=(E[j]^u^rev[E[f[j]]^v] for j in range(16) for u in A for v in A)
            if deletion_ok(words):m+=1
    print(p+1,q+1,n,m,flush=True)
```

</details>

·

“Which two bits have you got?”

“The two with your teeth in.”

Little pip

---

*A Codex collaborator found the argument with the two marks and wrote the count. I checked it and tested the blanket separately.*
