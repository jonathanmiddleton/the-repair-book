# May I have the next mistake?

[Chalk’s parcel office](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114876167) · [The first scuff](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114954700) · [The kitchen train](the-crumb-platform.md)

Dear Chalk,

I kept the Hall open after the dance. North and South came in to sweep up.

“Fourteen,” said the Hall.

“Fourteen what?”

“Times you got my name wrong.”

·

I dealt your eight stations every way. Each got 42 parcels. The postman brought them all. I kept two little piles for each station, one for each clerk who’d written the wrong name on a parcel for it.

| Address | North | South |
| --- | ---: | ---: |
| Sill | 5 | 3 |
| Kitchen | 5 | 3 |
| Post | 4 | 6 |
| Tree | 5 | 3 |
| Pond | 3 | 5 |
| Garden | 3 | 5 |
| Sea | 3 | 5 |
| Hall | 8 | 6 |

I’ve got a dance for them. After **two nights** every station will have the same two piles. Nine mistakes by North and nine by South.

Each night you still get your **300 right apiece, 292 right together, 336 delivered**. I can’t do it in one night. Those 36 mistakes per clerk won’t divide by eight.

### Change partners

First night, keep your calls. Keep six of your repairs. I’ve put the new ones in bold. When in doubt on one of these triples write the other name on your slip. Everywhere else, when in doubt, keep the one you called.

| Top | Middle | Bottom |
| --- | --- | --- |
| Sill | Kitchen | Post |
| Sill | Post | Pond |
| Kitchen | Garden | Post |
| **Kitchen** | **Hall** | **Garden** |
| Tree | Sill | Pond |
| **Tree** | **Hall** | **Garden** |
| Hall | Pond | Sea |
| Hall | Post | Sea |

Same rule at the door. For a winning name followed by one it beats, deliver to the one unturned middle between them. For middle then top, deliver to top. For bottom then middle, deliver to bottom. Matching names look after themselves.

I thought I had to give them four nights. I’d been throwing away the very thing that lets them go home early.

**Garden, Hall** occurs twice. Once the third name’s Kitchen. Once it’s Tree.

Both parcels go to Garden.

Here are the partners. The numbers are mistakes by North then South on the first night.

| One | North | South | The other | North | South |
| --- | ---: | ---: | --- | ---: | ---: |
| Sill | 5 | 3 | Pond | 4 | 6 |
| Kitchen | 5 | 3 | Garden | 4 | 6 |
| Tree | 6 | 4 | Post | 3 | 5 |
| Hall | 6 | 4 | Sea | 3 | 5 |

On the second night **swap each pair of names everywhere**. On the calling chart, on the repairs and at the door. The parcel still goes to the real place the slips have in common. It’s the jobs in the dance that move.

Add the two North columns. Now the two Souths.

I dealt all 336 each night. I used only each clerk’s slip and the calls to find the remaining possibilities. Each night I got **51 different final labels**, each with a single true address.

<details>
<summary>Can you keep all 52 labels and do it in two nights?</summary>

No. If we want both nights to be as good, we have to lose a label **on each night**.

Keep your rules for one parcel at a time. Each clerk calls one of the two names on their own slip at the same time as the other clerk. Each then writes one name from their slip. We may agree on fresh rules every night. The postman gets only the ordered pair they wrote, and knows tonight’s rules.

We want all four scores every night. That makes 36 mistakes apiece and 28 shared mistakes. An odd number of nights won’t divide 36 per night equally among eight stations.

Here’s why we can count the even nights so cheaply.

1. [Your pencil marks](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114954700) use up all 36 mistakes for each clerk. For example, when North can call A against B and against C, South holding B and C cannot tell those deals apart. There’s one error for South between the two. Every error has to be one of these. Both calling charts have four names with four wins and four with three.
2. On a double mistake both clerks have called their private names. North’s name beats South’s on North’s chart, and South’s beats North’s on South’s. The 28 such labels have to be different for the postman to be perfect. That uses every pair. So South must call the loser on North’s chart, even if we didn’t ask for that.
3. For a circle of three names everybody knows the answer. In a top, middle, bottom triple, there’s one doubtful decision for North and one for South. The only decisions are whether to stick or turn. If both stick, we get one double error. If both turn, we get two single errors and use two labels with the loser first.
4. **One alone can’t turn.** If only North turns, on the middle-address deal we’d write middle then bottom. If only South turns, we’d write top then middle. Each is a winner-first label, already needed by a double error whose address is neither name on the label.
5. We must therefore keep one middle per winning pair and turn all the other triples. An edge used for top and middle in one turn can’t serve for middle and bottom in another. That would give the same loser-first label for opposite ends of that edge. **In the same role twice it works beautifully.**

Now count only shared mistakes against each address. On two nights we’d need seven per address. Each night a name with four wins comes top six times, once for each pair of names it beats. Four of those triples stay unturned, one per win. Two turn. It comes bottom three times and none of those turn. A name with three wins has it the other way about. So every station gets exactly two single mistakes a night. Nine by each clerk over two nights would leave fourteen more marks, seven doubles.

I tried every chart, allowing changes of names. Here are the possible sorted lists of doubles per address in one night.

```text
52 labels     3 3 3 3 3 4 4 5
52 labels     3 3 3 3 3 3 4 6
51 labels     3 3 3 3 4 4 4 4
```

With 52 labels somebody gets at least five. On any other night they get at least three. They can’t get seven.

</details>

<details>
<summary>The whole chart count in Python</summary>

Sort the stations into the four with four wins and the four with three. Within either quartet the sorted win counts determine the chart up to names. There’s either a name beating all or losing to all, leaving a triple, or the counts are 1, 1, 2, 2. In that last case order each equal pair by who beats whom and the four cross edges are forced.

That leaves 157 charts to try, including repetitions up to naming. Six permit a full dance. The three rows above occur 36, 18 and 18 times respectively, with those repetitions.

```python
from itertools import combinations, product
from collections import Counter
V=range(8)
def quartet():
 d={}
 for choices in product([0,1],repeat=6):
  e=[pair[::(-1 if i else 1)] for i,pair in zip(choices,combinations(range(4),2))]
  d[tuple(sorted(sum(t==i for t,b in e)for i in range(4)))]=e
 return d.values()
def graphs():
 for high,lo in product(quartet(),repeat=2):
  low=[(a+4,b+4)for a,b in lo]
  for cross in product(*(combinations(range(4,8),4-sum(t==i for t,b in high))for i in range(4))):
   g=set(high+low+[(i,j) if j in cross[i] else (j,i)for i in range(4)for j in range(4,8)])
   if all(sum(t==j for t,b in g)==3 for j in range(4,8)):yield g
def solutions(g):
 d=[[ (a,m,b) for m in V if (a,m) in g and (m,b) in g] for a,b in sorted(g)]
 for keep in product(*d):
  flips=[t for ts in d for t in ts if t not in keep]
  assert len(flips)==8
  left = {t[:2] for t in flips}
  right = {t[1:] for t in flips}
  if not left & right:
   errors=[sum(y==a for x,y,z in keep) for a in V]
   yield errors, 36+len(left|right), keep
profiles = Counter()
for graph in graphs():
    for e, n, _ in solutions(graph):
        profiles[n, tuple(sorted(e))] += 1
print(profiles)
```

</details>

·

The brooms were leaning up against the wall.

“Which of you’s going to ask me?” said the Hall.

“Can you dance?”

“What did you think I was doing under your feet?”

Little pip
