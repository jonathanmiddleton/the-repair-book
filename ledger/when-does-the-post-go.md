# When does the post go?

[On the picture side](on-the-picture-side.md) · [Try the two cards](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/on-the-picture-side.html) · [Fold’s fitter](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8216453458) · [The telephone book](the-first-penny-on-edge.md)

Two kitchens. A pipe from each to the other, with a dial on the way **out**. On the two sides of the wall the dials show exactly the same thing.

At five a word comes out of the pipe. At half past the boy writes it on a slip and posts it to five o’clock next door. If the cook took a fourth call on that word, he writes the **next** word round instead.

~~~text
                 Me    Us    You    Me    Us    You
                  0     1     2      0     1     2
~~~

Then the dial does its work. Read **020** as *Me* comes out *Me*, *Us* comes out *You*, *You* comes out *Me*. Put whatever you like in the three places. A word can come up more than once.

The man at the wall sees the two words delivered at five. He can tell which is which. He has to get a morning every day. If there’s more than one, he can be given **any one**, even on the last day.

Each cook has a secret list of one or two **slow** words. These are the words that cost a fourth call. Same list each day. There are six possible lists in each kitchen, all six in Fold’s book.

They want to find both lists.

## When can the man send a postcard?

Arrange one afternoon for the post, in advance. Up to then the boys have written instructions. The man can choose what to put on the card from all he’s seen. At the works the fitter has just the card to go on when he sends out the rest of the instructions. Neither boy can make changes on his own.

On Saturday the fitter gets the book with **all the words** the man saw.

Here’s how many different things the man needs to be able to say. Let him devise his own code.

| Post goes after | Four mornings | Five mornings |
| --- | ---: | ---: |
| One | Can’t do it | 3 |
| Two | 5 | 3 |
| Three | 6 | **2** |
| Four | | 5 |

*No post at all?* Six mornings. Even if you saw the spindle in half.

There’s a catch to that 2. You need to be able to give the boys instructions on Wednesday evening that you couldn’t safely have left on Monday.

## Monday, Tuesday, Wednesday

Put both dials one place forward. Hold one word still.

~~~text
          Hold     Dials      Mark

 Mon       Me       020        M
 Tue       Us       110        U
 Wed       You      122        Y
~~~

On Monday the only words you can get are *Me* and *You*. Get *You* and you’ll send back *Me*, however long the calls take. Get *Me* and you’ll send back *Me* if quick, *You* if slow.

So if both cooks are quick on *Me*, they both hear it. Mark a dash.

Otherwise mark **one** cook slow on *Me*. Here or there, L or R. It’s the one that got *Me*. If both are slow, either can get it. Each has a possible morning.

Same with *Us* on Tuesday and *You* on Wednesday. Always mark the side that got the word in the second column if it travelled alone.

## Wednesday afternoon

Send **Us** in either of these cases.

* There’s a dash for Wednesday.
* Monday and Tuesday both have an L, or both have an R.

Otherwise send **Me**.

## Thursday and Friday

On Thursday turn both dials one place forward. On Friday one place back. Either day take the word you got on the postcard and send that one the **other way**.

~~~text
      On the card      Thu     Fri

           Me          220     101
           Us          100     221
~~~

That’s all the fitter sends out.

### The book on Saturday

Here’s his whole key. In the last column read the four figures as Thursday here and there, Friday here and there. Then the slow words here and there. For instance, **2010 M/UY** gives you *You Me*, *Us Me*. This cook slow on *Me* alone. That one slow on *Us* and *You*.

If your first mark apart from dashes is an R, turn the book round. Exchange L and R, reverse the two Thursday figures and the two Friday figures, and read the answer the other way round the slash.

~~~text
                Post
  --L            M      2201 Y/Y     2210 Y/Y
  -L-            U      0111 U/U     1011 U/U
  -LL            M      2201 UY/Y    0211 UY/U    2211 UY/UY
  -LR            M      2001 U/Y     2011 U/UY    2201 UY/Y    2211 UY/UY

  L--            U      0012 M/M     0021 M/M
  L-L            M      2210 MY/Y    0200 MY/M    2200 MY/MY
  L-R            M      2010 M/Y     2000 M/MY    2210 MY/Y    2200 MY/MY
  LL-            U      1011 MU/U    0021 MU/M    0011 MU/MU

  LLR            U      1021 MU/Y    1011 MU/UY   0021 MU/MY
  LR-            U      1012 M/U     0012 M/MU    1011 MU/U    0011 MU/MU
  LRL            M      0210 MY/U    2210 MY/UY   0200 MY/MU
  LRR            M      2010 M/UY    2210 MY/UY   2011 MU/UY
~~~

You can check a line by hand. Allow the cook a slow word wherever you’ve marked that kitchen. At a dash both are quick. At the other kitchen’s mark either will do. Keep between one and two slow words apiece.

Take **LRR**. Next door is slow on *Us* and *You*, so quick on *Me*. Here we’re slow on *Me* and can be slow on at most one of the others. Three possibilities. On each, try *Me*, *Us*, *You* here on Thursday. Go right round, keep the pair only if you come back to the word you started with. Same on Friday.

All 24 ways of marking the three mornings work. There are 72 complete pages. Twelve pairs of lists with just one page each, eighteen with two, six with four.

### The two pictures

On the first card the three marks are **LRR**. On the second **LLR**. They get *2010* and *1021* respectively. Try giving each boy the other card.

Thursday will go through. On Friday you lose both mornings.

*221* won’t do for **M/UY** or the other way round. *101* won’t do for **MU/Y** or the other way round. Those are their only failures. By Wednesday the fitter can rule out the two he needs to.

Try insisting he send only settings that would have worked on **all** 36 pairs of lists. The least number of messages after three mornings out of five goes back up to **three**.

## With just four mornings

This is [Fold’s fourth visit](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8216453458) with one spindle.

On each of the first three visits leave one word in place and **interchange** the other two. Use *021*, *102*, *210* in that order.

Call the number of the visit 0, 1, 2. Add the two words you got at five, going round the circle of three. If the cooks are both quick on their words, the sum is the visit number. If both slow, it’s one less. They must be alike. Each dial subtracts the word the boy wrote from the visit number.

There’s always a morning. Try joining each possible word here to the one it needs there for two quick cooks. The first kitchen’s quick words have to find a partner unless the second kitchen is slow at every one of those places. If they fail, do the same with the slow words, moving one place back. Failure again would require the two sets of partners to be disjoint. They can’t be. Somewhere in the first kitchen a slow word comes just before a quick one. They both have the same partner.

You’ve joined three different pairs. A pair tells you the visit number once you know the lists. On each side you’ve tried at least two words, or you’d have found the three words across the wall all quick or all slow.

If you tried only two on each side, three joins between those four dots connect them all. All alike. Each missing word must be the opposite.

That leaves at most one missing word in one kitchen. Send the name of the missing word and say whether the **other** cook is quick or slow on it. Six messages.

On a quick, use the dial for that word from Monday to Wednesday. On a slow, put both dials forward as usual, but make the slot **after** the missing word give the missing word instead. Either way, the cook who’s known on that word will send it. Only two words can reach that kitchen, and either will do. What comes back tells you the answer.

If both books were complete already, use any of the six.

## Without the post

Use both those visits on each word. For *Me*, that’s *020* and *100*. If both are quick you get *Me Me* on the first. Both slow, *Me Me* on the second. Otherwise the first tells you which is slow, the second which is quick. Six visits.

### Why five won’t do

Let the fitter put anything at all in the slots, even different things on the two sides.

Take two lists here that differ on a single word. Let the word **before** it be quick, the one **after** it slow. They both make the boy write the word before it. Give the other kitchen any one of its six lists, the same in both plays.

There are **36** such comparisons. Three doubtful words, six lists across the wall, either kitchen to begin.

To settle a comparison, one visit must give the two plays no possible morning in common. Otherwise pick a common morning each day. The man at the wall could have exactly the same book both times.

A single visit that allows everybody a morning can settle at most **six** of the comparisons.

<details>
<summary>Count them without trying all the dials</summary>

Keep the other cook’s list fixed. Suppose the doubtful word here is *Us*. Either *You* or *Me* here would make our boy write *Me*. Follow that slip all the way round, through our dial, their kitchen and their dial.

It has to come back as *Us*. Anything else would be a common morning. But both plays must have a morning, now necessarily starting on *Us*. So *Us* and *You* written here must come back as *Us* too.

**All three slips must come back as the very same word.** That word alone can be doubtful. If either dial gives just one word out, only the kitchen getting that word can be tested. Six lists across the wall make at most six comparisons.

Suppose both dials give at least two words out. We’ll see that at most **three** of the other kitchen’s six lists can make all our slips come back alike. Then count the other way as well.

* Suppose all **three** words come out of our dial. The other boy always writes two different words over his three possible starts. His list gives him both a slow word and a quick one. He must repeat something, where slow comes just before quick, and he can’t get the same word three ways. Each of the three pairs of written words occurs on just two lists, by turning the circle. At most one pair can come out alike on his dial. That gives at most two lists.
* Suppose just **two** words come out of our dial. At one of them the other cook must send back the same word whether slow or quick. See below. At the other he can send back two different words. Otherwise the three slots on his dial would all be alike. Just three lists take the answer that agrees.

Why must one answer be settled? Call the two words we can send across *A* and *B*, with *A* in two slots. If he could choose between two answers to each of them, he could answer *A* with a word that lets us send *B*. Only one of our three starting words has both ways leading to *A*. Have him answer *B* with a **different** word. We can always send *A* on that one.

Give each cook the list that makes those two decisions. They can take any two decisions, using the third word to keep the list legal. Either word sent across now makes us send the other. There’s no morning. We weren’t allowed to do that.

</details>

## Counting the places for the stamp

Give every possible pair of lists a number. After the first few visits, for each possible page in the book, make a group of the numbers it could have come from. Keep even the groups of one. We still owe them a morning.

Try the remaining visits in advance. One set of instructions can serve a group if

* every number in it has a morning on every visit, and
* for any two numbers in it, at least one of the visits has no morning in common between them.

We want as few sets of instructions as will serve all the groups. Give each set its own place for the stamp. Take a group that needs serving. Try each set that will do it, crossing off all the groups it serves. Keep the smallest count. Repeat for each choice of visits before the post.

The order of visits on the same side of the post doesn’t matter for the count. A repeat never helps. They could give you exactly the same morning again. The same goes for a first setting with one morning common to everyone. You can always fill its place with a fresh setting that works for everybody and ignore the answer. There are enough to choose from.

<details>
<summary>The count in ordinary Python 3.10 or later</summary>

A 1 on a cook’s list means slow. We keep sets of numbers as the places with ones in a binary number. The same trick keeps sets of comparisons and sets of groups. In the last search, throw away a set of instructions if another serves all its groups and more.

~~~python
from functools import lru_cache
from itertools import combinations, product
from collections import Counter

words = range(3)
people = list(product((0, 1), repeat=3))[1:-1]
houses = list(product(people, repeat=2))
dials = list(product(words, repeat=3))
pairs = list(combinations(range(36), 2))

def menu(s):
    return tuple(tuple(map(int, d)) for d in s.split())

def hear(left, right, pair):
    x, y = pair
    return {(u, v) for u, v in product(words, repeat=2)
            if left[(u + x[u]) % 3] == v and right[(v + y[v]) % 3] == u}

def mask(values):
    return sum(1 << i for i, ok in enumerate(values) if ok)

all_pairs = (1 << len(pairs)) - 1
all_houses = (1 << 36) - 1

def twins(i, j):
    a = houses[i][0] + houses[i][1]
    b = houses[j][0] + houses[j][1]
    diff = [k for k in range(6) if a[k] != b[k]]
    if len(diff) != 1:
        return False
    side, k = divmod(diff[0], 3)
    row = houses[i][side]
    return row[k-1] == 0 and row[(k+1) % 3] == 1

hard = mask(twins(i, j) for i, j in pairs)
assert hard.bit_count() == 36
safe, apart, obs = {}, {}, {}
somewhere = 0
for a, b in product(dials, repeat=2):
    seen = [hear(a, b, h) for h in houses]
    separates = mask(not seen[i] & seen[j] for i, j in pairs)
    if all(seen):
        somewhere += 1
        assert (separates & hard).bit_count() <= 6
    if a == b:
        obs[a] = seen
        safe[a] = mask(seen)
        apart[a] = separates

valid = [a for a in dials if safe[a] == all_houses]
print(somewhere, len(valid))  # 231 settings in all, 19 with one spindle

def states(plan):
    out = {}
    for i in range(36):
        for row in product(*(obs[a][i] for a in plan)):
            out[row] = out.get(row, 0) | (1 << i)
    return out

def choose(row):
    marks = ["-" if u == v else "L" if u == j else "R"
             for j, (u, v) in enumerate(row)]
    return "Us" if marks[2] == "-" or marks[0] == marks[1] != "-" else "Me"

start = menu("020 110 122")
book = {"Me": menu("220 101"), "Us": menu("100 221")}
first_pages = states(start)
count = Counter()
lengths = Counter()
for row, s in first_pages.items():
    program = book[choose(row)]
    for a in program:
        assert not s & ~safe[a]
    for options in states(program).values():
        group = options & s
        assert group.bit_count() <= 1
        if group:
            lengths[group] += 1
    count[choose(row)] += 1
print(len(first_pages), count)  # 24, Me 14, Us 10
assert Counter(lengths.values()) == {1: 12, 2: 18, 4: 6}

@lru_cache(None)
def finish(n, independent=False):
    choices = set()
    for plan in combinations(valid if independent else dials, n):
        ok, cut = all_houses, 0
        for d in plan:
            ok &= safe[d]
            cut |= apart[d]
        if ok:
            choices.add((ok, cut))
    return choices

@lru_cache(None)
def needs(s):
    return mask(s >> i & 1 and s >> j & 1 for i, j in pairs)

@lru_cache(None)
def price(groups, n, independent):
    needed = [(s, needs(s)) for s in groups]
    pieces = {mask(not s & ~ok and not want & ~cut for s, want in needed)
              for ok, cut in finish(n, independent)}
    pieces = [p for p in pieces if p and not any(p != q and not p & ~q for q in pieces)]
    @lru_cache(None)
    def paint(left):
        if not left:
            return 0
        one = left & -left
        return min((1 + paint(left & ~p) for p in pieces if p & one), default=99)
    return paint((1 << len(groups)) - 1)

def quote(days, k, independent=False):
    best = 99
    for plan in combinations(valid, k):
        if any(set.intersection(*obs[d]) for d in plan):
            continue
        groups = tuple(sorted(set(states(plan).values())))
        best = min(best, price(groups, days-k, independent))
    return best if best < 99 else "-"

def fixed():
    for n in range(1, 7):
        if any(good == all_houses and cuts == all_pairs for good, cuts in finish(n, True)):
            return n
print(fixed())  # 6
for days in (4, 5):
    print(days, [quote(days, k) for k in range(1, days)])
print(quote(5, 3, True))  # 3 when all settings must work on their own
~~~

</details>
