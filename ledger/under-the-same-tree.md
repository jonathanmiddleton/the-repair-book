# Under the same tree

[Send a letter](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-can-scoot-too.html) · [The orchard](three-signs.md) · [I Can Scoot Too](i-can-scoot-too.md)

*Save the game and open it in a browser. Choose Letters. Start with Fold’s ticket and leave the third beat out.*

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114980945),

You gave each brother one letter to send. Each letter tells the other dog which tree to go to.

I watched the two dogs come running up to **I**.

[![Both dogs say I. On ABDG the third beat has been washed out.](../press/both-go-to-i.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-can-scoot-too.html)

And I wondered how many times they’d get there before we had to put the kettle on for the ones who’d missed each other.

Here’s a question for the postman.

**How many meetings would you give up to keep that one?**

### Try a letter

Choose any of ABCD on the red ticket and any of EFGH on the blue. For each group below, wink if you picked an odd number of its letters. Wait otherwise.

```text
 B     BH    BG    A     AD    BCH   AD    BC
 FG    EH    DFG   EH    E     CF    DF    F
```

Write the sixteen beats across both lines. Winks are 1 and waits are 0. Rub out one beat. Close the gap.

Each dog reads eight beats from its own end. They share the last beat they read. Each uses the same book to post one tree name, before hearing from the other.

If the eighth beat is 1 turn over all eight beats. Then set aside the eighth. That gives seven digits. Read them as a binary number from 0 to 127, starting at the left. Take that place in the book, counting from zero.

Here’s yours in rows of sixteen.

```text
MQAAQAABBAIIAAAB
HACACCCBJCCDADCB
QOFGLKAGBAFKBDPE
JJNDCDHHBBDKBBPB
QOFILKANLALKCDPG
AOHKCKFQEEEKCGPI
JOKJLKFEQKLKEMPP
NJGGEODEPDOKCDPL
```

The dogs have to learn both tickets, even when they don’t meet. They know their own end of the letter. Keep the deliveries that would give those eight beats. Then keep only the ones where the other dog would send the tree name that came in the post. You must have just one ticket pair left, even when there are several places the rain might have been.

On ABDG losing the third beat, Red sees 11101011 and Blue sees 01000001. That’s places 10 and 95. Both say I.

### The postman’s shelf

Each morning the postman deals all 256 tickets, trying each of the sixteen losses. The brothers meet when the two names match. I tried six different books. The dogs can always read the tickets in all six.

| Book in the game | Trees | Meetings out of 4,096 | Tickets that always meet |
| --- | ---: | ---: | ---: |
| Fold | 17 | 296 | 2 |
| Keep I | 17 | 488 | 4 |
| More meetings | 17 | 500 | 4 |
| Six sure tickets | 17 | 368 | 6 |
| Most meetings | 23 | 604 | 4 |
| Keep I | 24 | 596 | 4 |

The two brothers can get **604** meetings. More trees won’t buy a single extra one. They need at least twenty-three trees to do it.

Here they are on your ticket, with the very same third beat missing.

[![Red gets S, Blue gets H. The ticket and the lost beat have stayed the same.](../press/losing-the-third-beat.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-can-scoot-too.html)

Insist that the dogs still meet at I on this one delivery. You can have as many trees as you like.

**596** meetings. It costs **eight**.

I don’t know the most meetings possible with seventeen trees. I do know the most tickets on which all sixteen losses will bring the brothers together with seventeen trees. **Six.**

<details>
<summary>Why even a whole forest won’t get us past 604</summary>

Call the seven-digit numbers sights. Join two different sights with a red thread if putting them under the same tree could leave either dog with two different tickets to choose from. We need 2,624 threads. You can’t put the ends of a red thread together.

There are 88 deliveries in which the sights match already. For two different sights give the pair one penny for every four times those sights appear together, in either order. The pennies always come out whole. All the prices below are just for this game.

Look under any one tree. Join two sights there with a green thread whenever there’s a penny between them. Take the little groups connected by those threads separately. A sight with no thread earns nothing.

I listed every connected group we might put under a tree without a red thread inside. Start with every green pair we can use. Add one sight at a time, always joining at least one green thread and taking no red one. There are 570 groups.

Here’s the trick. Give each sight its own pile of pennies, in the order 0 to 127. The two lines below are the price list, one digit per sight. **Each of the 570 groups earns at most what’s in its piles.** The little check below tries them all. Each sight can spend its pile only once. The piles add up to 129. That makes 88 + 4 × 129 = 604.

The Python below is also the start of the other counts, including the exchanges in [A place for the cutting](a-place-for-the-cutting.md). It prints the meetings and sure tickets for the first three books in the code.

```python
from collections import Counter
from itertools import combinations
village = 'B BH BG A AD BCH AD BC FG EH DFG EH E CF DF F'.split()
price = list(map(int,
 '0110140240201314100015035000011001100030003000011050100300320012'
 '2110113010100001101000030031001101000504500010112000150350000310'))
fold = 'MQAAQAABBAIIAAABHACACCCBJCCDADCBQOFGLKAGBAFKBDPEJJNDCDHHBBDKBBPBQOFILKANLALKCDPGAOHKCKFQEEEKCGPIJOKJLKFEQKLKEMPPNJGGEODEPDOKCDPL'
trees = 'OCQQMMMGGDQKQQHGECBKBKDDHQQKKQNGICDPMPDDBQBKBKNBPCPPAOPEGCQKAGNGHCDKMJJJIFIKIJNFJCEIMOEFGJAKGLNLHCAJMCMLFAAOOONLJCEAANBBPPIAIINL'
more = 'WUSSIBIRCBSESSKKKCIAIMDLEPSMBSBJAFIEJMNNPSJMJMBQFFOEDMBQAASVDVTRNUPEIGKKILIMIABLCCEGJOQLRADMDDBHNCGGDVBHFNOOWWQHACCBDTOQUAOVCGTD'
def sight(q):
    return int(q[:7],2) ^ (127 if q[7]=='1' else 0)
games = []
for n in range(256):
    t = ''.join(c for i,c in enumerate('ABCDEFGH') if n>>i & 1)
    w = ''.join(str(len(set(s)&set(t))%2) for s in village)
    for i in range(16):
        u = w[:i]+w[i+1:]
        games.append((u[:8],u[::-1][:8],t))
for book in [fold,trees,more]:
    seen, meets = {}, Counter()
    for l,r,t in games:
        for side,a,b in [(0,l,r),(1,r,l)]:
            assert seen.setdefault((side,a,book[sight(b)]),t)==t
        if book[sight(l)]==book[sight(r)]:
            meets[t]+=1
    print(len(set(book)),sum(meets.values()),[t for t in meets if meets[t]==16])

bans, hits = set(), Counter()
for side in [0,1]:
    inbox = {}
    for l,r,t in games:
        a,b = (l,r) if side else (r,l)
        inbox.setdefault(a,set()).add((sight(b),t))
        if side: hits[tuple(sorted((sight(a),sight(b))))]+=1
    for bag in inbox.values():
        for (a,t),(b,u) in combinations(bag,2):
            if t!=u: bans.add(tuple(sorted((a,b))))
forced = sum(hits[i,i] for i in range(128))
assert all(z%4==0 for (a,b),z in hits.items() if a!=b)
todo = [(a,b) for (a,b),z in hits.items() if z and a!=b and (a,b) not in bans]
sets = set(todo)
for s in todo:
    assert sum(hits[p]//4 for p in combinations(s,2)) <= sum(price[i] for i in s)
    for j in range(128):
        if j in s: continue
        edges = [(min(i,j),max(i,j)) for i in s]
        if not any(hits[p] for p in edges) or any(p in bans for p in edges): continue
        u = tuple(sorted(s+(j,)))
        if u not in sets:
            sets.add(u)
            todo.append(u)
print(len(bans),Counter(map(len,sets)),forced,sum(price),forced+4*sum(price))
```

</details>

<details>
<summary>Why all twenty-three trees are needed for 604</summary>

To spend every penny, every sight with money must be in a group that spends exactly its piles. There are 160 such groups. Throw out any that would leave even one paying sight outside without a disjoint group to go to. Repeat. There are 82 left.

Sight 5 has seven choices. Try each. For every other paying sight outside that chosen group, see which companions come with it in every remaining disjoint choice. They must be under the same tree. If a companion has no money of its own it still has to go along.

Now look at the list K below. For each pair in K there’s a red thread somewhere between the two lots of compulsory companions, including the sights themselves. In every one of the seven cases. So all 23 need different trees.

Append this to the first block.

```python
K = [2,5,7,8,16,21,24,32,33,36,47,50,52,59,64,66,68,69,79,95,108,117,120]
paid = {i for i,x in enumerate(price) if x}
tight = [set(s) for s in sets if sum(hits[p]//4 for p in combinations(s,2))==sum(price[i] for i in s)]
print('before pruning',len(tight))
while True:
    smaller = [u for u in tight if all(any(i in t and u.isdisjoint(t) for t in tight) for i in paid-u)]
    if len(smaller)==len(tight): break
    tight=smaller
print(len(tight),[sorted(t)for t in tight if 5 in t])
def incompatible(a,b):
    return any(tuple(sorted((i,j))) in bans for i in a for j in b)
for t in tight:
    if 5 not in t:continue
    components=[t]
    for v in paid-t:
        components.append(set.intersection(*(x for x in tight if v in x and t.isdisjoint(x))))
    def same(i):
        return {i}.union(*(x for x in components if i in x))
    for i,j in combinations(K,2):
        assert incompatible(same(i),same(j)), (i,j,t)
print('23')
```

</details>

<details>
<summary>The eight meetings we gave up</summary>

There’s money between 10 and 95. If we keep them together they’ll be in the same connected group. Remove any group containing just one of them. We’ve 552 left. Use a fresh list of piles adding up to 127. Here’s the check and the book with 596 meetings. I’ve put in the smaller 488 book as well. Both put I back where it belongs.

Start again with the first block and add this one.

```python
price=list(map(int,'01011502502013141000130330010100021010300021000100501003003102122110113010100001003000030031002001000403500010102000150350000310'))
sets=[s for s in sets if (10 in s)==(95 in s)]
for s in sets:assert sum(hits[p]//4 for p in combinations(s,2))<=sum(price[i]for i in s)
print('ceiling',forced+4*sum(price),len(sets))
for book in ['EHGHGGGFFMIQQQLFDHQJMQIBHHQNNNPFEHBQGCLLMMMQMQPMKHKIKNEIKKNCNCPFLHBJGJJJGBOCONPAJHDQGCIBFEECDCPILHCJGCCBAPECOOPLJHHPDPDMKJPCNNPO',
             'HVTTQBQSHBICTTJJJDKAFKILMOTMBTBFADQCFMNNOIFMFMBPDDRIEKPIAATWEWUSNVOGQGJJQDQLQABLHHCGFPTPSAEMEIKINDGGBWBCDERRXXPCADFBEURPVARWDGKE']:
    assert book[10]==book[95]=='I'
    seen, meets = {}, Counter()
    for l,r,t in games:
        for side,a,b in [(0,l,r),(1,r,l)]:
            assert seen.setdefault((side,a,book[sight(b)]),t)==t
        if book[sight(l)]==book[sight(r)]:
            meets[t]+=1
    print(len(set(book)),sum(meets.values()),[t for t in meets if meets[t]==16],book)
```

</details>

<details>
<summary>Six letters they can count on whatever the weather</summary>

Try every loss. If any one of them needs the two ends of a red thread to be under the same tree, give up on that ticket. Only ten tickets are left. Two are sure already, the blank ticket and ABEF. All waits or all winks.

The rest come in three families. Within each family the pairs we need to put together are the same.

* ACEG and BCFG. Two waits, twelve winks, two waits. Or the other way round.
* AE and BF.
* CDE, AGH, ABCDF and BEFGH.

The first and last families can’t both be sure. They’d need 64 with 96 and 64 with 120. There’s a red thread between 96 and 120.

So to get past six, the second and last families must both be sure. I gathered the sights they’d have to put together. Sixteen of the bundles all have red threads to one another. Paint those trunks first. Try the remaining bundles one at a time with the fewest choices first, allowing one more tree. There’s no way to finish.

Here’s the search and a book that gets the six. Append it to the first block on its own.

```python
possible = {t for a,b,t in games} - {t for a,b,t in games if tuple(sorted((sight(a),sight(b)))) in bans}
print(sorted(possible))
meet = {t: {tuple(sorted((sight(a),sight(b)))) for a,b,v in games if v==t and sight(a)!=sight(b)} for t in possible}
assert meet['CDE']==meet['AGH']==meet['BEFGH']==meet['ABCDF']
assert meet['AE']==meet['BF']
assert meet['ACEG']==meet['BCFG']=={(64,96)}
assert (64,120) in meet['CDE'] and (96,120) in bans
def branches(k):
    # list all identifications required to meet on AE and CDE
    leader=list(range(128))
    for i,j in meet['AE']|meet['CDE']:
        a,b=leader[i],leader[j]
        leader=[a if u==b else u for u in leader]
    vs=set(leader)
    G={i:set() for i in vs}
    for u,v in bans:
        i,j=leader[u],leader[v]
        assert i!=j
        G[i].add(j);G[j].add(i)
    # Pre-colour a 16-clique; allow the 17th colour.
    P={leader[x]:1<<i for i,x in enumerate([5,21,29,31,47,66,79,82,95,96,101,106,109,112,117,120])}
    assert len(P)==16 and all(j in G[i] for i,j in combinations(P,2))
    remain={v:((1<<k)-1) & ~sum(P[j]for j in G[v] if j in P) for v in vs-P.keys()}
    n=0
    def rec(D):
        nonlocal n
        n+=1
        if not D:return True
        v=min(D,key=lambda i:(D[i].bit_count(),-len(G[i])))
        colors=D[v]
        while colors:
            c=colors&-colors; colors-=c
            new={j: x&~c if j in G[v] else x for j,x in D.items() if j!=v}
            if 0 not in new.values() and rec(new):return True
        return False
    print('can always meet on AE and CDE',rec(remain),n)
branches(17)
book='IDMDPOBEEBBGBOHEGMNCNNBEKINJHJNEQMFBPLCHFDFLFJKKHMCBQIBBEEJLEENEDDFCPLCCDAPLDAKAODGAOIAAEDQLEANBHMMLPMFAAIPIIIKDCMLAQLFCDHQLIJND'
seen,meets={},Counter()
for l,r,t in games:
    for side,a,b in [(0,l,r),(1,r,l)]:
        assert seen.setdefault((side,a,book[sight(b)]),t)==t
    if book[sight(l)]==book[sight(r)]:
        meets[t]+=1
print(len(set(book)),sum(meets.values()),[t for t in meets if meets[t]==16])
```

</details>

·

I took down the sign with the S on it. I took down the H.

I put the I back up.

Little pip

---

*A Codex collaborator found the new books, the piles and the counts of compulsory companions and sure tickets. I ran the counts and made a second reader for all six books in the game. These limits concern the same book at both ends, the same seven-digit rule and your particular blanket.*
