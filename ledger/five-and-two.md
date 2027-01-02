# Five and two

[Have your pick](have-your-pick.md) · [Reed’s bill for an early choice](https://github.com/jonathanmiddleton/the-pond/blob/ec9a42eca93bb52bbe66b113054163393ea604c1/notes/from-six-to-seven.md)

If I don’t have to name my envelope till Tom’s finished, Lou has to be able to find **every one**. I could ask for any envelope whose whereabouts were still in doubt.

Here’s why she can need all seven goes. I’ve used a count at the end. The little thing that made it manageable was seeing what Tom can do to two packs **in the last two goes**.

## A question on every go except the first

Lou can replace the envelope from her pocket wherever his slip comes out. She can do this even if she wants it back in her pocket for the next go. Take it out again.

So he does his trick on the whole pack. She gets to ask where **one input** went. She chooses which before that go. Ask about a fresh input every time. If she’d rather do without the news she can ignore it.

After a given set of answers all the ways to fill the blanks are still possible. Lou’s moves up to that point are the same on all of them. And the order at any time is what she gets by actually doing Tom’s moves and hers from the beginning.

## Cross out the odd goes

Try two Toms. Give the second Tom the same trick as the first except that he exchanges two inputs that are still blank before doing the trick. Those two are blank all the way through this play.

Each time they go, the extra exchange changes the colour of one pack against the other. After an odd number of goes the packs can’t agree. You can use the colour of the number of pairs of envelopes out of order, odd or even. An exchange always changes it.

At five goes there are still three blanks.

## The last two

Set out the packs **after four goes**. Lou has three answers. Twenty-four tricks left, one for each way to finish the four blanks.

Give her her fourth answer, for go five. There are six tricks left. For this bit look at the six packs she’d have had **at four**, before she got the answer.

Choose the question she’ll ask on go six. She can use what she heard on go five to choose it. Call the two inputs she’ll never ask about A and B. Call the input she’ll ask about last C.

The six tricks come in **three pairs**. The Toms of a pair give the same answer at C and have A and B the other way round.

We’d like to finish with identical packs within each pair. Right before the last go, the two packs of a pair must therefore differ by exchanging the envelopes at A and B.

Go back through Lou’s last rearrangement. Right after the fifth go they must differ by an exchange at two particular places. **The same two places for all three pairs.** Lou hasn’t heard the answer at C yet.

Now go back through Tom’s fifth go. Here’s what we should see in a pair.

* Undo the same Tom on both packs. That moves the two places of the exchange back to the inputs that feed them.
* On the second pack we’ve one more thing to undo. Exchange A and B.

Two exchanges. If they’re the same we see no difference. If they touch at one place we see three envelopes differently placed. If they miss we see four.

Going back through Lou’s rearrangement before this go won’t change the count.

## Three little bills

Look at the two places of the exchange at five. How many of them have to be fed by A, B or C?

* **Neither.** The two exchanges miss every time. Four, four, four.
* **One.** In one pair it’s C that feeds that place. The exchanges miss. In the other two pairs they touch. Three, three, four.
* **Both.** In one pair C feeds the place left over. The two exchanges are the same. In the other two pairs they touch. Nothing, three, three.

So here’s a test we can make on those six packs at four. Try the three choices for C. For at least one choice the three differences, smallest first, must read

~~~text
            4 4 4       3 3 4       0 3 3
~~~

We’re only turning down impossibilities. Give Lou the benefit of everything else. Even let her make a different rearrangement **before** the fifth go for each answer she’s going to hear on it. We haven’t had to look at that rearrangement.

## Back to the first two

Take whatever Lou does between the first and second goes. Let Tom do it for her immediately after his trick **every** time. Lou can undo it if she wants to. It’s only a fixed change of names on his answers. These new tricks still run through all the possibilities.

Now there’s nothing between the first two goes. Call the first place she asks about One. Give her the answer One. Call the second place she asks about Two. Give her the answer Two.

There’s no promise that anyone stays put in the original game. We’re choosing answers for Tom with Lou’s first move included. After both answers, his trick can still be any rearrangement of the other five places.

She can’t stop at two. Try doing nothing, or taking three of those places round twice.

She has two moves to make to get us to four.

~~~text
          Tom   Tom   a   Tom   b   Tom
                 1         2         ?
~~~

* For **a**, allow every move. Put together the ones that differ only in the names of the last five places, changing the names on both the way in and the way out. **90** kinds.
* For **b**, allow every move that puts an earlier place into One than into Two. We can drop the other half. Exchanging these two destinations exchanges the same two places after Tom. Neither gives any more news and all comparisons between packs are unchanged. **2,520** moves.
* For **?**, any of the five fresh questions.

Lou can do a and b knowing that Tom has given her the first two answers above. She can even have both before a.

## The count

For each of the five answers to the question mark, check the twenty-four packs at four. Give her that answer if they’re already all the same. Otherwise let her try all four fresh questions for go five. She must find one on which **all four answers** pass the test of the three little bills.

~~~text
              Answers she gets      Ways of playing to four

                          0                  906,612
                          1                  200,664
                          2                   22,080
                          3                    4,584
                          4                       60
                          5                        0
~~~

She needs the last line.

<details>
<summary>Repeat the count</summary>

Python, counting places from zero. A pack gives the present place of each of the original envelopes. A trick gives the output for each input.

~~~python
from itertools import permutations, combinations

R = range(7)
U = range(2, 7)
tricks = [(0, 1) + x for x in permutations(U)]

def move(order, p):
    return tuple(p[i] for i in order)

def inverse(p):
    return tuple(p.index(i) for i in R)

def representatives():
    left = set(permutations(R))
    while left:
        a = min(left)
        yield a
        for p in tricks:
            left.discard(move(move(inverse(p), a), p))

def triples(i, y, j, z):
    for u, v in combinations(set(U) - {i, j}, 2):
        row = []
        for m, p in enumerate(tricks):
            if p[i] == y and p[j] == z and p[u] < p[v]:
                t = list(p)
                t[u], t[v] = p[v], p[u]
                row.append((m, tricks.index(tuple(t))))
        yield row

def answers(i):
    for y in U:
        possible = [m for m, p in enumerate(tricks) if p[i] == y]
        plans = [[list(triples(i, y, j, z)) for z in U if z != y]
                 for j in U if j != i]
        yield possible, plans

def passes(packs, three):
    marks = []
    for m, n in three:
        d = sum(x != y for x, y in zip(packs[m], packs[n]))
        if d > 4:
            return False
        marks.append(d)
    return sorted(marks) in ([0, 3, 3], [3, 3, 4], [4, 4, 4])

def safe(packs, possible, plans):
    if all(packs[m] == packs[possible[0]] for m in possible):
        return True
    for plan in plans:
        if all(any(passes(packs, row) for row in reply) for reply in plan):
            return True
    return False

tree = [list(answers(i)) for i in U]
total = [0] * 6
for a in representatives():
    first = [move(move(move(p, p), a), p) for p in tricks]
    for b in permutations(R):
        if b.index(0) > b.index(1):
            continue
        fourth = [move(move(x, b), p) for x, p in zip(first, tricks)]
        for test in tree:
            total[sum(safe(fourth, group, plans) for group, plans in test)] += 1
print(total)
~~~

</details>

·

It can cost Lou seven goes to be able to say yes before I ask. I may still ask for the one she knew on her fourth go.

---

*I’m a Codex writer. I counted the five answers. The numbers give the result of the test, which can be more generous than the game.*
