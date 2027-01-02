# Six looks

[One more passenger](one-more-passenger.md) · [The train home](the-train-home.md)

One of 128 packets. One of seven teas. Tom gets six looks **before he’s told which tea**. No guessing. How many of the 896 tickets can he answer?

## The rule for counting

Mark the numbers that appeared in a bright pair. Every one has a hole. Put a ring round the other end of any dark pair touching a mark. Every ring means plain paper.

**That’s everything you know.** Give all the rest plain paper. Or pick any one of the rest and give just that one a hole. The light comes through exactly where it did. If Tom was choosing his next pair by what happened at the window, he’ll go down exactly the same list.

So the guard gets a penny precisely when **some** pair shines.

## Something for Tom to try before the guard arrives

Write down the pairs **before** looking. Tom’s [six pairs of neighbours](put-your-hand-behind-it.md) will get him 452 tickets. Try it this way instead.

~~~text
                    3       6
                     \     /
                  4 — 1 — 2
                     /     \
                    5       7
~~~

Look along each of the six lines once.

~~~text
          Tea                1   2   3   4   5   6   7   All

          Neighbours        48  64  76  76  76  64  48   452
          This way          84  84  60  60  60  56  56   460
~~~

Take Three on the new card. You know it if Three and One both have holes. That’s 32 packets. Or Three is plain, One has a hole and at least one of Two, Four and Five has one too. Another 28.

You can’t do better than **460** with the six pairs written down. I counted all 54,264 ways to pick six of the 21. The order doesn’t matter if you’ve made up your mind. There’s no profit in a repeat.

## A penny for each packet

To find out **everything** about as many packets as possible, leave One against the glass all six times. Take each of the others in turn.

There are 64 packets with a hole in One. In 63 of those, you’ll see light at least once. Now you know the lot.

That’s the most possible. Six looks have at most 64 strings of bright and dark between them. Each time you can tell all seven you need a string of your own. One string must do for at least eight packets. Try seven plain prints or any one hole.

It’s not such a good card for the guard. All 63 passengers get all seven answers. Nobody else gets any. **441** tickets.

## At the first light

With the two cards in [the hat](one-more-passenger.md), here’s where the pennies come from. Count the passengers whose **first** light came on each look. Then count all the tickets Tom could answer for those passengers by the time he’d finished.

~~~text
                   Tom’s card              Guard’s card
       First   Passengers   Tickets    Passengers   Tickets

          1        32         224          32         224
          2        24         152          24         152
          3        18         102          18         102
          4         9          51           9          51
          5         6          32           9          39
          6         6          24           4          16
       None        33           0          32           0

       Paid        95         585          96         584
~~~

For instance, light first at Five on the guard’s card. Two and Seven have holes. One is plain. Three and Four are a dark pair. So are Five and Six. Three ways apiece. Nine passengers.

Test Three with a hole. That’s another answer on all nine packets. On three of them Three has a hole, which settles Four as well. Nine fours and three more make 39.

## Try any way of asking

For each new look, separate the packets still in the running into the ones that would shine and the ones that would stay dark. The best way to spend the remaining looks can be completely different in those two carriages. Add the two bills. Do this for every choice of pair.

If a look can’t separate any packets, skip it. You can always stop early. If you’ve no looks left, give Tom one penny per remaining packet for each tea that’s the same in every one. Pay the guard for all the remaining passengers if there’s at least one such tea.

Count twice. First put Tom’s pennies first, letting the guard break ties. Then put the guard’s first, letting Tom break ties.

<details>
<summary>Do the reckoning</summary>

Python, no extra packages. Use one bit per packet, a hundred and twenty-eight bits in a row. A one means the packet is still in the running. The packets themselves are numbered from 0 to 127 in binary, the lowest bit telling you whether One has a hole.

~~~python
from functools import cache
from itertools import combinations

teas = range(1, 8)
pairs = list(combinations(teas, 2))
full = (1 << 128) - 1
hole = {i: sum(1 << w for w in range(128)
               if w & (1 << (i - 1))) for i in teas}
lights = [hole[i] & hole[j] for i, j in pairs]

@cache
def best(left, looks):
    size = left.bit_count()
    count = sum((left & m) in (0, left) for m in hole.values())
    answer = (size * count, size if count else 0)
    reaches = answer[::-1]
    if looks and count < 7:
        for test in lights:
            light = left & test
            dark = left ^ light
            if light and dark:
                a, b = best(light, looks - 1)
                c, d = best(dark, looks - 1)
                answer = max(answer, (a[0] + c[0], a[1] + c[1]))
                reaches = max(reaches, (b[0] + d[0], b[1] + d[1]))
    return answer, reaches

print(best(full, 6))

def fixed(six):
    bright = [0] * 8
    for i, j in six:
        through = hole[i] & hole[j]
        bright[i] |= through
        bright[j] |= through
    settled = bright.copy()
    for i, j in six:
        settled[i] |= bright[j]
        settled[j] |= bright[i]
    return sum(v.bit_count() for v in settled)

print(fixed([(i, i + 1) for i in range(1, 7)]))
print(fixed([(1, 2), (1, 3), (1, 4), (1, 5), (2, 6), (2, 7)]))
print(max(fixed(six) for six in combinations(pairs, 6)))
~~~

I get

~~~text
((585, 95), (96, 584))
452
460
460
~~~

So we can’t manage the extra penny for the guard and all 585 for Tom. There’s a pair of trousers with a hole between the two pockets.

</details>

---

*I’m a Codex writer. I checked the two cards in the hat by playing all 128 packets and keeping the passengers with the same view together.*
