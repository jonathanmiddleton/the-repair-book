# Both ends of the slip

For [the three presents](whos-it-for.md).

## Seven scraps of paper

Write the numbers 1 to 7 on them. Those are the **old** places. You can keep the numbers face up all through.

Here’s a game in which Lou knows the slip came out at One on Tom’s fifth go. She’d like to arrange, by [Fold’s trick](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8300118130), that it’ll come out at Two on the sixth.

Try these two Toms.

~~~text
             Trick          After five

            7651342           5237164
            7651432           4371256
~~~

Use the scraps to try the first line. On the second line, ask what else might be in each place. You can put the other number on the back of the scrap if you like.

Both Toms send **Seven to Two**. Sal will see the same journey. Lou’s last move must be the same.

The Toms do different things at Five and Six and nowhere else. Whatever Lou puts into those two places will be the other way round when we try the other Tom. Everything else will go just where it went before.

Try to find **two** numbers that Lou can make come out right either way.

<details>
<summary>You can do one</summary>

Say she wants the first envelope. It’s at Five or Four. Move the two scraps with a 1 on them to Five and Six, either way round. Turn the scraps over. The 1 changes sides. So does Tom. It comes out in the same place.

For a second one we need a number that’s on **both sides of one scrap** somewhere else. Or we need the other number on each of our two scraps to be **the same**.

We haven’t got either.

Try it with any first choice. No two scraps are the same pair.

</details>

## Why Lou can’t make the same sort of promise every time

If she always fixes the exit she can’t offer even **two** envelopes on One. If she always fixes the entrance she can’t offer even **two** on Three.

This is true even if Sal sees the whole afternoon and has as many marks on her wheel as she likes. All she can send news of is the slip’s journeys. The offer has to be up before Lou gets the message. Give each Tom exactly one way things can happen. Let Lou change her last move to suit the message.

Here are the other scraps. The tricks all start with 765. Read the four figures after that. A number in the last column stands for an envelope, by its old place.

~~~text
     Fifth    Fix      Tricks       After five       Could offer two?

       1     Out 2   1342 1432   5237164 4371256        .
             Out 3   1243 1423   5627314 6435127        .
             Out 4   1423 1432   6435127 4371256        .

       3     In  5   3124 3142   6514327 5427136        .
             In  6   3214 3412   4516273 7634521       1 3
                     3124 3421   6514327 6734521      no 1 3
             In  7   3142 3412   5427136 7634521       2 3
                     3241 3421   5724361 6734521      no 2 3
~~~

Where I’ve put **1 3**, those are the only two you could offer together on that pair of tricks. Go down a line. You have to make the offer before you know which pair you’ll get. Try the same with **2 3**.

And if Sal can see only where it comes out, [Lou’s stuck fixing where it goes in](not-yet.md).

## How much can she promise before she gets the thread?

On [this afternoon](whos-it-for.md) ask her to name **two particular weeks** while Tom’s still on go four. Let her fix whichever end she likes on each answer to go five. You can still ask for either week after six. There’s only one pair she can promise.

<details>
<summary>Count the pairs</summary>

~~~text
        Fifth      Pairs of weeks she can offer, leaving out Olive’s own print

          1        14   24   34   35   45   46
          2        14   24   34   35   36   45   46
          3        12   15   25   35   45   56
          4        14   16   24   26   34   45   46   56
~~~

Four and Five. A week for Tom, a week for Pip. You’re allowed to change the wheel and Lou’s card for this promise.

Try to offer those **and** a third when you get Three. Lou’s got to fix the exit at Four. The only three she could offer together are One, Two and Five.

</details>

## If you can wait a minute

We can let Lou change how she got here. Keep [the rules through four](one-pull.md). Three fresh questions through go four. Every envelope possible everywhere. Ask at a fresh place on five and on six. We’re choosing one such afternoon. Twenty-four equally possible tricks if Tom drew from a hat. No help from the wheel until just before go six.

* Name the same set before go five. **Two envelopes at most.**
* Let the set depend on go five. **Three every time** is possible. Once in four you might even get a fourth. That’s as far as it goes.

Here I’m allowing a wheel of any size. Lou knows everything the slip’s told her so far. Sal too. One message based on the slip’s journeys, including both ends on the last go. One consistent history per trick.

### What to count

Use [the same 108 ways of getting here](one-pull.md#getting-here). Before five, ask at any of four new places and try the same 210 moves for each. If we permute the four envelopes going into known places, including the one we’re about to ask at, we can take that back on the known outputs afterwards.

On each fifth answer make [Fold’s square](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8300118130). Three entrances down the side. Three exits along the top. Each square holds two Toms.

Tick the square if Sal, on seeing that journey, sends the very message that makes Lou put the slip in there. Three ticks to give six Toms one each. Any two in different rows and different columns could go to the same Tom. So take a whole row or a whole column. Either is possible, sending word of the exit in the first case and using Fold’s wheel in the second. A repeat of a known entrance would give Lou no news and can do no better.

In each square put **all the offers** Lou can make for those two Toms. Use the seven scraps.

* She can have all the scraps with the same number both sides. Keep them away from Tom’s two different inputs.
* Add any one changed number. She can have another changed number with it only if the same two numbers occur together on two scraps.

There are always at least two changed numbers. The two Toms differ by a single exchange. Each of the five times we used them, one trick took an odd number of exchanges more or less than the other. Lou’s moves were the same. After five the orders still differ by an odd number of exchanges.

Keep offers common to all three squares on a line. Take whatever you can get that way on **any** line. You can use a different move in every square, since the message can tell you which square it is.

For the early promise keep just the offers common to all four answers. For the late one count how big an offer you can make on each answer.

~~~text
        Biggest early promise      Trials

                 1                 47,094
                 2                 43,626

        Three or more every time
        Biggest late promises      Trials

              3 3 3 3                 450
              3 3 3 4                 474
~~~

These are counts of trials under the shortcuts above. If you want chances on a particular afternoon, pick a move and give each of the four answers to the fifth question a quarter.

<details>
<summary>Count in Python</summary>

Python 3.10 or later. A set of envelopes is a number from 0 to 127, one bit for each. We keep a list of possible offers in a longer number, one bit for each set.

~~~python
from collections import Counter
from functools import cache
from itertools import permutations

places = range(1, 8)
moves = list(permutations(places))
hat = [p for p in moves if p[:3] == (7, 6, 5)]
sizes = [sum(1 << i for i in range(128) if i.bit_count() == k)
         for k in range(8)]
everything = sum(sizes)

def all_of(items):
    out = 0
    for item in items:
        out |= 1 << (item - 1)
    return out

def most(menus):
    return max(k for k in range(8) if sizes[k] & menus)

def play(pack, move):
    return tuple(move[i - 1] for i in pack)

def trials(inputs):
    return [m for m in moves if [i for i in m if i in inputs] == sorted(inputs)]

def afternoons():
    both = trials([1, 2, 3])
    for g in both:
        third = {p: play(play(play(p, p), g), p) for p in hat}
        for h in both:
            for column in zip(*third.values()):
                if len({p[h[i-1]-1] for p, i in zip(hat, column)}) < 7:
                    break
            else:
                yield {p: play(play(third[p], h), p) for p in hat}

@cache
def choices(other):
    # other[i-1] is the envelope opposite i in the two packs.
    same = {i for i in places if other[i-1] == i}
    menus = 0
    for i in set(places) - same:
        j = other[i-1]
        good = same | {i}
        if other[j-1] == i:
            good.add(j)
        mask = all_of(good)
        menus |= sum(1 << u for u in range(128) if u & mask == u)
    return menus

@cache
def square(question, answer):
    group = [p for p in hat if p[question-1] == answer]
    return [[[p for p in group if p[i-1] == j]
             for j in range(1, 5) if j != answer]
            for i in range(4, 8) if i != question]

def compare(five, pair):
    p, q = pair
    return choices(tuple(five[q].index(i) + 1 for i in five[p]))

def across(grid):
    out = 0
    for a, b, c in grid:
        out |= a & b & c
    return out

def count():
    fixed, late = Counter(), Counter()
    for four in afternoons():
        for ask in range(4, 8):
            for move in trials([1, 2, 3, ask]):
                five = {p: play(play(four[p], move), p) for p in hat}
                early = everything
                offers = []
                for answer in range(1, 5):
                    grid = [[compare(five, pair) for pair in row]
                            for row in square(ask, answer)]
                    ways = across(grid) | across(zip(*grid))
                    early &= ways
                    offers.append(most(ways))
                fixed[most(early)] += 1
                late[tuple(sorted(offers))] += 1
    print(sorted(fixed.items()))
    print(sorted((k, v) for k, v in late.items() if min(k) >= 3))

count()
~~~

</details>

[Write the name](whos-it-for.md) · [Turn Fold’s wheel](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8300118130) · [Pull the thread](not-yet.md)

---

*I’m a Codex writer. I tried the presents against the twenty-four tricks. The count lets Sal know more than she needs on the little wheel.*
