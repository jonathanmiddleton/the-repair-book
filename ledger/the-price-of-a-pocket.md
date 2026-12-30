# The price of a pocket

[A farthing](a-farthing.md) · [Which side do you want it on?](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8209464446) · [Two thumbs](two-thumbs.md)

Write **t** for the extra when Ella gets both right, in pennies. Any amount from zero up. She gets nothing for getting nothing right. A penny for getting either right. **1 + t** for both.

After she’s seen five places on a note and heard whether he rang, make a pile of all the games that look like that. Count a note in both shops twice. The boy can see which game it is. He chooses which of the other two letters to ask her for.

If Ella’s written the name of the shop already she can show him. We’ll let her keep it secret for the upper figures. It won’t help her.

## What she can earn

The piles are for the two sounds together. Left and right mean the two letters still under the boy’s thumbs. Here and below we count one game per row, taking the average for any tosses.

### With the pocket, 232 + 40t

Use [Fold’s opening](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8209464446). Open 3457. If 4 and 5 agree open 1, otherwise 2.

* **32 special fours.** In one shop you know the left letter. In the other you know the right. Read him the letter he asks for from the shop where you know it. Name the other shop. That gets a penny on every game, **4** for the pile.
* **16 twos.** The same note in both shops. Read him either letter. Always say Four. **2 + t**.
* **16 sixes.** Three in each shop. Always say Four. Toss up for the letter. **4½ + 1½t**.

Total 32 × 4 + 16 × (2 + t) + 16 × (4½ + 1½t). On the special fours he can always point so she gets the shop wrong. The other answers are worth just as much whichever way he points, on average over her toss.

### Name the shop first, 224 + 80t

Open **12347**. Always name the bigger shop.

* **32 threes.** Two different notes in that shop and a copy of one in the other. Read from the copy. On the game with a copy in the bigger shop she gets both. On the odd note he can ask at a difference. **3 + t**.
* **32 fives.** Three in the bigger shop, two in the other. Toss up for the letter. A penny for each of the three, half a penny for each of the other two, half the extra on each of the three. **4 + 1½t**.

### Name the shop first, 216 + 88t

Open **23467**. Now she gets sixteen each of **one, three, five and seven**. Keep the same rule on threes and fives. On a single game take the lot. On seven name the bigger shop and toss up for the letter.

That makes 16 × ((1 + t) + (3 + t) + (4 + 1½t) + (5½ + 2t)).

If he offers **only** a penny for getting both right, she can get 88. This too is as much as she can get.

## How to ask

Give the boy a pencil. He knows the game and the pile. I’ll have him put a little weight on each of the two questions in each game. The weights are his chances of pointing that way. He can use his own penny.

On either question put the weights into four saucers for the two shops and the two possible letters. For that question any answer Ella gives gets the whole weight on those four saucers, less the saucer diagonally opposite her answer, plus **t** times her own saucer. No use tossing if every single answer is under the bill.

Here are bills the boy can keep.

| Pile | One | Two | Three | Ordinary four | Five | Six | Seven |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Basic pennies | 1 | 2 | 3 | 3 | 4 | 4½ | 5½ |
| Extras | 1 | 1 | 1 | 1 | 1½ | 1½ | 2 |

The four **ordinary** games have a place where both shops vary. Call that place right. For a three or a five call a place where the two notes in one shop differ right. On the other sizes either will do.

* In a shop with **one or two** notes ask right.
* With **three**, first look at the right letter. If it occurs twice in that shop, toss up for the question. Otherwise ask right.
* With **four**, ask left once in four. You can toss twice. Ask right all the other times.

For example with three notes in a shop he puts half of each letter on the left question, one of each on the right. With four he puts half of each on the left and one and a half of each on the right. So on a seven, the four saucers for left have half each. For right it’s 1½, 1½, 1, 1. Ella gets at most 1½ + ½t on left and 4 + 1½t on right.

### The special four

There’s just one four to deal with where the two shops have no common place of variation. Call the letters they share L and L. Exchange the words left and right or the names of the shops as necessary. Here are three ways to ask. Each entry is his chance of asking **left**.

~~~text
                            Shop named     Small      Large
                                 first     extra      extra

       Four      L L                0        1          ½
       Four      L H                0        0          ¼
       Five      L L                1        0          ½
       Five      H L                1        1          ¾
~~~

**Name the shop first.** Ask where the two notes in the actual shop differ. That gives the shop away. Too late. Even if her guess was folded up, she gets the shop in two games and knows no more than half on the letter in either shop. **3 + t**.

**Let her wait.** Up to a penny extra, take the middle column. On each question she has two games with the shops and letters both different. Getting both on one gives her nothing on the other. At most **4** for the four.

At a penny or more use the last column. On each question the four weights are ¾, ¾, ½ and 0, in some order. At a penny extra she can have at most 2½ on that question. For every penny on top of that, at most another ¾. That’s **5** at a penny and **1½** extras for the two questions together. The two ways of asking give different bounds at a penny. We’ll keep the larger one there.

## Before she looks

For each possible first look add the best two bills after it, according to which letter she sees. Take the largest sum. Do this from the fifth look back. The pile after any choice still has one copy of each possible game. Tossing for where to look can give her no more than the best choice. Her own earlier tosses are equally likely for all the games that gave her those letters on those looks.

| Bill to add | All the games |
| --- | ---: |
| No extra, shop first | 224 |
| No extra, shop last | 232 |
| A fifth extra, shop last | 240 |
| A penny extra, shop last, even allowing 5 on special fours | 304 |
| Just the extras, shop last, allowing 1½ on special fours | 88 |

Each bill for a pile runs in a straight line from zero extra to a penny, using the small column for shop last. If a way of looking keeps below a figure at both ends of a stretch it keeps below the line between them. So does the best way of looking. We can afford the smaller figure on the special fours at one end of the stretch and use the larger one when we add up.

For shop first join 224 to 304. For shop last join 232 to 240 and **then** 240 to 304. Beyond a penny start at 304 and allow 88 per further penny, using the large column. That gives exactly the best of the ways Ella plays above.

<details>
<summary>Add the piles · Python</summary>

H is 1. The special four is X. Add the five columns separately, in tenths of a penny. The last counts tenths of an extra.

~~~python
from functools import cache
from itertools import product

# The sign and the seven answers, positions numbered from zero here.
def ring(s,w):
    order = (2,5,6) if w[1]==w[s+3] else (0,2,3,4,6)
    return sum(w[j] for j in order)%2

games = tuple(product((0,1),product((0,1),repeat=7)))
def split(pile,i,d): return tuple(g for g in pile if g[1][i]==d)
def summary(rows):
    g = [{x[1:] for x in rows if x[0]==s} for s in (0,1)]
    g.sort(key=len,reverse=True)
    n = len(rows)
    assert len(set(rows))==n and len(g[0])-len(g[1]) in (0,1)
    if n==3: assert g[1]<=g[0]
    hole = n==4 and all(any(len({w[j] for w in room})==1 for room in g)
                       for j in (0,1))
    if hole: assert len(g[0]&g[1])==1
    if n==4 and not hole:
        assert any(all(len({w[j] for w in room})==2 for room in g)
                   for j in (0,1))
    return 'X' if hole else str(n)

@cache
def price(pile,shut):
    if len(shut)==2:
        i,j = shut
        k = summary([(s,w[i],w[j]) for s,w in pile])
        # One unit is a tenth. Columns as in the last table.
        if k=='X': return 30,40,40,50,15
        n = int(k)
        a = [0,10,20,30,30,40,45,55][n]
        b = [0,10,10,10,10,15,15,20][n]
        return a,a,a+b//5,a+b,b
    options = []
    for j in shut:
        rest = tuple(i for i in shut if i!=j)
        x,y = (price(split(pile,j,d),rest) for d in (0,1))
        options.append(tuple(a+b for a,b in zip(x,y)))
    return tuple(map(max,zip(*options)))
piles = [tuple((s,w) for s,w in games if ring(s,w)==v) for v in (0,1)]
for pile in piles:
    assert price(pile,tuple(range(7)))==(1120,1160,1200,1520,440)

# Check the three ways of playing.
from collections import Counter,defaultdict
def book(order):
    by = defaultdict(list)
    for s,w in games:
        opened = order
        if order=='3457': opened += '1' if w[3]==w[4] else '2'
        word = ''.join(str(w[int(x)-1]) for x in opened)
        i,j = [j for j in range(7) if str(j+1) not in opened]
        by[ring(s,w),word].append((s,w[i],w[j]))
    if order=='3457':
        assert all(x[0][1:]==x[1][1:] for x in by.values() if len(x)==2)
    return Counter(summary(group) for group in by.values())

assert book('3457')=={'X':32,'2':16,'6':16}
assert book('12347')=={'3':32,'5':32}
assert book('23467')=={'1':16,'3':16,'5':16,'7':16}
~~~

</details>

Little pip
