# The first penny on edge

[Eight on his side](eight-on-his-side.md) · [Open the drawer](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/eight-on-his-side.html) · [Fold’s two pipes](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8215916221) · [Reed’s two clocks](https://github.com/jonathanmiddleton/the-pond/blob/d8f02f43d2367058e587e6375150a167d9604dd6/letters/the-second-snail-back.md)

It’s after breakfast. The two players each know the six orders on their own side. Each would like the other to have a list, with the word that came through the pipe to go with it.

**We’re acting out one morning that could have happened.** Leave the cooks’ instructions exactly as they are. Neither cook gets to see a list in advance. The players have the books and can work out what the cook would have done with any of the three words.

Four starts. Six has to start writing back when he’s had just six of her twelve photographs.

## Down the pipes

The words in order are *Me*, *Us*, *You*, then *Me* again. At five the cook receives a word. After the calls, at half past, the boy sends it back to five o’clock in the **other kitchen**. Move on one word if a fourth call was needed. In three calls or fewer, send the word as it came. The dial on the pipe moves on one more in any case.

Here’s what comes **out of the far end** for two of Fold’s breakfasts.

~~~text
                           In at five
                    Me         Us         You

       456          You        You        Me
       236          You        Me         Me
~~~

On 456 the cook takes four calls on *Me*. The boy writes *Us*. It comes out *You*.

There’s no breakfast in Fold’s card on which the cook is quick on all three words. There’s none on which he’s slow on all three either. If both cooks were quick on every word, the two dials alone would move us on two places. We’d never get back to our starting word. The second isn’t allowed in the original game.

No word can give you itself. So, on any breakfast, **one word comes out twice**. Otherwise you’d have to go all the way round the triangle in one direction or the other. The word that comes out twice is the one to watch. Put either of the other two in, it comes out. Put the word itself in and it gives you the one that comes out once.

This gives Four a way to start without knowing a thing about the other hotel.

1. **Send the word that comes out twice.** Write down your orders too.
2. Six, see what your end makes of her word. Send that back with your orders.

If their two favourite words are different, each sends their own favourite. If they’re alike, Six sends the word he gets just once. Either way something different comes back to Four. She puts that through her own end and gets the very word she sent him.

So the two pipes agree. Fold had 2,000 pairs of breakfasts that could happen one way and 2,096 that could happen two ways. We get one of the ways every time. The two dials move us on two places, the two boys together must make it three. Just one fourth call between them.

*Could Four take the other word to begin?* She’d have to get her favourite back. Give Six a breakfast whose favourite is the third word. He’d send her that instead. All three favourites turn up.

## The book for the drawer

Divide Reed’s twelve prints into lots. Two snails, six edges, four daisies. With an hour’s leave either way, each print goes back in its turn or swaps with a neighbour. No print moves twice. Use the order in which **you** got them to begin with.

The small pencil numbers on the backs are for following an individual photograph. They have nothing to do with the numbers in the book. In the book **21** means the second snail you got, then the first. For instance, if Four sends prints 2 and 1, Six sends 2 and 1 straight back by writing **12**.

~~~text
     Snails       12   21

     Edges        123456   123465   123546   124356
                  124365   132456   132465   132546
                  213456   213465   213546   214356   214365

     Daisies      1234   1243   1324   2134   2143
~~~

Make 65 places. Each string of edges in turn with each string of daisies in turn. Keep **two lines at each place**. The two lots of snails. Enough for the two possible outgoing words on every breakfast, with one place left over.

Here are the first five places.

| Edges | Daisies | Eggs | Send 12 | Send 21 |
| --- | --- | --- | --- | --- |
| 123456 | 1234 | 56 | **You** | Me |
| 123456 | 1243 | 3 | **You** | Us |
| 123456 | 1324 | 36 | **You** | Us |
| 123456 | 2134 | 456 | **You** | Me |
| 123456 | 2143 | — | I will | **Will you wait for me?** |

The first to write uses the bold entry on each row. For the rest, put a 1 for an egg, a 0 for none, Room One first. Count up from 000000 to 111111 within each of these lots, leaving out the breakfasts above.

* More with **You** twice, to the end of place 40. Open with **12**.
* Those with **Me** twice, places 41 to 56. Open with **12**.
* Those with **Us** twice, places 57 to 65. Open with **21**.

On each breakfast the line with the other snails is for the word that comes out once. The whole book is under *Find a place* in the clocks.

### The third photograph

Eight strings of edges start with 1. Five start with 2. So the first edge cuts the book after place 40. If you know you’re getting an opening, you can do this.

| First snail | First edge | What Six has | Openings |
| --- | --- | --- | --- |
| 1 | 1 | You | 39 |
| 1 | 2 | Me | 16 |
| 2 | 2 | Us | 9 |
| 2 | 1 | Will you wait for me? | 1 |

The first two photographs are both snails. There are just two ways to send them. **This is the first hour you can be sure.**

Six got the snails at Six and Seven. At Eight he has the first edge. That gives him everything he needs for his whole reply. If it’s the question we’ve given him his answer. If it’s an order he has the word for his own end and knows his own breakfast. He can start at Twelve without seeing any of the daisies.

### How lucky was Fold?

Use one and the same book of telephone calls in both houses. Among the [112 books](five-drawing-pins.md) leaving just ten spares, 32 have no morning with all three words quick. For each of these all three favourite words occur. I’ve used the words in the order of the three starting rooms as before.

Keep the two reports of any breakfast together at a place, the two letters together at another. Give the first writer all the favourites and the question. For the first edge to do the job there are just four beginnings for four different things to say. So each thing must have a beginning of its own. The question has to share its end of the book with either **39** or **24** breakfasts, all with the same favourite. That’s sufficient too. Put the question and that favourite at one end, the other two favourites at the other.

Six books do it.

~~~text
        Me    Us   You      Books

        17     8    39        1
        16     9    39        1    Fold
        14    11    39        2
        13    12    39        2
~~~

<details>
<summary>The extra count</summary>

Run this after the count in [Five drawing pins](five-drawing-pins.md).

~~~python
from collections import Counter

many = Counter()
for book in starts:
    if book[0] & book[1] & book[2]:
        continue
    counts = [0, 0, 0]
    for x in range(64):
        send = [(i+1+(not (m >> x & 1))) % 3 for i, m in enumerate(book)]
        counts[next(w for w in range(3) if send.count(w) == 2)] += 1
    assert min(counts) > 0
    many[tuple(counts)] += 1
print(sum(many.values()))
print({sizes: n for sizes, n in many.items()
       if {25, 40} & {t+1 for t in sizes}})
~~~

</details>

## The station master’s stool

Four is about to send her first snail. It’s just before Twelve on her side. On the other side it’s just before Six.

Take the first six prints on her side in pencil order, the last six on his. Snails 1 and 2, edges 3 to 8, daisies 9 to 12. They’ve been giving the pictures back in order. Each clock tells its owner what to send. Snail at Twelve and One, edge at Two through Seven, daisy at Eight through Eleven.

Six might have begun six hours ago. If it was about Five and Six you couldn’t tell. The whole line he sends is what you’d do if you had nothing to say.

By Eight on his side Four has sent **21 1**. If she’s writing first, this has to be the question. If she’s answering his *You*, every one of the 39 breakfasts with *You* twice is possible. She sends the other word. There’s no need for any of these stories to differ by one pencil mark up to now.

Try 456. The marks on the prints, her side first on each line, go like this.

~~~text
      Her clock    12   1   2   3   4   5   6   7    8   9     10    11

        Four        2   1   3   4   5   6   7   8   10   9    12    11
         Six        7   8   9  10  11  12   2   1    3   4     5     6
~~~

That’s the question. For 456 exchange the last two numbers on Four’s line. Those ten exchanges in common are as many as two different messages from Four can have. After eleven you’ve no choice of print left.

### 236

Let the station master keep the stool, as long as he likes.

On 236 Four sends *Me* and Six, with 56, sends *You*. Each sends their favourite whichever writes first. His line looks just like giving the pictures back in order, hers is **12 213465 1243** either way. He can have started six hours before her or six hours after. You can keep the whole record, with the times and pencil numbers, before, during and afterwards.

Hold him to 56. She has the same line both ways just when her favourite differs from *You*. Sixteen and nine make **twenty-five**. You can try all of them under *When did they begin?*

<details>
<summary>Check Fold’s calls and the 4,096 pairs of breakfasts</summary>

Ordinary Python 3.10 or later. A guest says Yes or No and gives their ticket number. Put those who want eggs first, then those who don’t, each lot in room order. Take a finishing call whenever you can. On a tie take the lowest room.

~~~python
from collections import Counter
from itertools import permutations, product

orders = range(64)
words = range(3)
def lit(x, i):
    return x >> (6-i) & 1

def ticket(x, i):
    if lit(x, i):
        return "Y" + str(sum(lit(x, j) for j in range(1, i+1)))
    return "N" + str(i + sum(lit(x, j) for j in range(i+1, 7)))

card = {
    1: ". 65 23 64 64 . 53 - - - - -",
    3: "- - 2 21 25 2 45 52 45 - - -",
    6: "- - - - - 42 . 14 14 12 12 .",
}
pencil = {(1, "N4", "Y"): 2, (1, "Y1", "Y"): 6, (3, "Y2", "Y4"): 6}

def phone(x, w):
    first = (1, 3, 6)[w]
    left = list(orders)
    calls = []
    while len(left) > 1:
        i = next((j for j in range(1, 7)
                  if len({ticket(z, j) for z in left}) == len(left)), None)
        if not i and not calls:
            i = first
        if not i:
            r = calls[0][1]
            box = card[first].split()[6*(r[0] == "Y")+int(r[1])-1]
            i = int(box[len(calls)-1])
            if len(calls) == 2:
                key = calls[1][1]
                if first == 1:
                    key = key[0]
                i = pencil.get((first, r, key), i)
        calls.append((i, ticket(x, i)))
        n = len(left)
        left = [z for z in left if ticket(z, i) == ticket(x, i)]
        assert len(left) < n and len(calls) <= 4
    assert left == [x]
    return calls

work = [[phone(x, i) for i in words] for x in orders]
assert [sum(len(row[i]) < 4 for row in work) for i in words] == [14, 40, 20]
post = [[(i+1+(len(row[i]) == 4)) % 3 for i in words] for row in work]

def twice_once(p):
    return next(t for t in permutations(words, 2)
                if p.count(t[0]) == 2 and p.count(t[1]) == 1)

pair = list(map(twice_once, post))
common = [p[0] for p in pair]
assert list(map(common.count, words)) == [16, 9, 39]
assert all(p[i] == (b if i == a else a)
           for p, (a, b) in zip(post, pair) for i in words)

def prints(n):
    return ["".join(map(str, p)) for p in permutations(range(1, n+1))
            if all(abs(i-j) <= 1 for i, j in enumerate(p, 1))]

places = list(product(prints(6), prints(4)))
assert len(places) == 65
roll = [x for a in (2, None, 0, 1)
        for x in ([None] if a is None else [z for z in orders if common[z] == a])]
for place, x in [(3, 7), (4, None)]:
    roll.insert(place, roll.pop(roll.index(x)))
def line(x, rare):
    swap = rare ^ (common[x] == 1)
    return ("21" if swap else "12", *places[roll.index(x)])

question = ("21", *places[4])
answer = ("12", *places[4])
read = {line(x, r): (x, pair[x][r]) for x in orders for r in (0, 1)}
read[question], read[answer] = "?", "!"
assert set(read) == set(product(prints(2), prints(6), prints(4)))

def heard(s):
    return s[0][0] + s[1][0]

key = {"11": 2, "12": 0, "22": 1, "21": "?"}
assert key[heard(question)] == "?"
def reply(s, y):
    a = key[heard(s)]
    return answer if a == "?" else line(y, a == common[y])

joins = Counter()
for x, y in product(orders, repeat=2):
    first = line(x, False)
    last = reply(first, y)
    a, j = read[first]
    b, i = read[last]
    assert (x, y) == (a, b)
    assert post[x][i] == j and post[y][j] == i
    assert (len(work[x][i]) == 4) != (len(work[y][j]) == 4)
    joins[sum(post[x][u] == v and post[y][v] == u
              for u, v in product(words, repeat=2))] += 1
print(joins)
assert joins == {1: 2000, 2: 2096}
assert all(reply(question, y) == answer for y in orders)

idle = line(3, False)
assert idle == ("12", "123456", "1234")
def alike(n):
    return [x for x in orders
            if "".join(reply(idle, x))[:n] == "".join(question)[:n]]
assert len(alike(3)) == 39 and alike(10) == [7] and alike(11) == []
any_time = [x for x in orders
            if reply(idle, x) == line(x, False)
            and reply(line(x, False), 3) == idle]
assert len(any_time) == 25 and 25 in any_time
~~~

</details>
