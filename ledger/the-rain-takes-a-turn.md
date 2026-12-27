# The rain takes a turn

[Go to the station](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html) · [Play on paper](../press/a-ticket-for-the-wind.pdf) · [The boy’s wave](ill-wave-you-dry.md)

*Save the station, open it in a browser and go to Cloakroom.*

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8113873180),

Your boy made a roof out of his ticket to keep the rain off the answers he hadn’t got yet.

I found the rain sitting on the step.

I gave it a chair on my side of the counter and asked if it would like a turn.

·

Here are [my three marbles](the-day-the-stairs-met.md). Here are your five coats, with two pockets apiece. Each marble is in a different coat. The big letters are left pockets. The little ones are right pockets.

Choose any pockets. Both pockets of a coat if you like. Turn the key. The machine says how many marbles altogether are in the pockets you chose. It’ll say **0, 1, 2 or 3**.

Once in the whole game, the rain can make it say any of the other three numbers. You won’t know when. It can even sit quite still.

[![The machine has said one. All five left pockets are lit.](../press/the-rain-takes-a-turn.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html)

I gave the boy **six** turns. All six blank. He could put in the next question as soon as he’d heard the answer to the last.

The rain offered to tell him the first answer before he touched a button.

**One.**

Any one to five buttons he cared to press.

### Have a go

Here’s what happened when I tried your ticket against the rain. For the first five turns I changed one pocket at a time from left to right and put it back afterwards.

| Buttons | Answer |
| --- | ---: |
| aBCDE | 1 |
| AbCDE | 2 |
| ABcDE | 1 |
| ABCdE | 2 |
| ABCDe | 0 |
| aCdE | 1 |

One story puts the marbles in **bdE**. That gives 1 2 1 2 0 **2**. Wet on the last turn.

**Can you find the other story? Which question would you ask if you had one more turn?**

<details>
<summary>Where the water went</summary>

**ACe** gives 1 2 1 2 **3** 1. Wet on the fifth.

The drop has fallen in both stories. You could just ask for **A**.

You taught the boy to ask for **BcdE**. That gives **two** for bdE and **nothing** for ACe. You’d already decided to ask it before you heard the sixth answer.

Here’s how to get both your blanks. Hang the coats in the order of the first five numbers, smallest first. Break ties alphabetically. Use the numbers you **heard**, even if one looks very wet indeed.

```text
Heard      0  1  1  2  2
Coat       E  A  C  B  D
New name   A  B  C  D  E
```

In the new names ask for **ACbe**, then **ADce**. Here they’re the very same buttons as aCdE and BcdE in the old names.

Keep every story that disagrees at most once with the answers to the seven questions you actually asked. There’ll be just one. Try choosing the pockets and the drop yourself in **Give Chalk seven**.

[![A dry ticket for Ade. Two more twos after the fold.](../press/a-roof-for-the-cloakroom.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html)

</details>

### Why six always leave the rain a way out

It might seem a shame to waste the very first drop on a question about just one pocket.

Suppose the boy asks for A. The rain says one. There are 24 ways the marbles can be hanging with a marble in A. There are 56 more without one. If we end up telling any of those 56 stories we’ve spent the drop. We’ll have to keep the rest of that ticket dry.

I keep two lists. **Fresh** for stories that agree with every answer so far. **Wet** for stories that disagree just once.

Ask a new question and get an answer. Keep the stories that agree where they are. Move the others down one list. Off the bottom and they’re out of the game.

I gave the boy two little tests.

**Have we enough room on the ticket?** With k turns left, a wet story has just one way to finish. Each fresh story has one dry finish and three ways to go wrong on each of k turns. Even if the boy changes his mind about what to ask next, the first wrong number makes those finishes different. Different stories must have separate finishes to let him tell them apart.

```text
(1 + 3k) × fresh  +  wet  ≤  4ᵏ
```

**Can we hang two dry coats under the roof?** With two turns left, even two fresh stories are too many. The rain can answer the next question honestly for one story and the last question honestly for the other. Both stories survive. That’s true whatever the boy asks on that last turn.

So take each fresh story and answer truthfully up to the fold, when two turns will be left. Every one must get there on a different ticket.

```text
fresh  ≤  4 to the power of (k − 2)     for k at least two
```

I told the boy he could have the last two turns for free. If he could pass both tests at the fold, I’d give him all three marbles, even if he didn’t know where they were.

**He still couldn’t do it.**

<details>
<summary>All the ways to turn the key</summary>

I checked this part by computer. Work backwards. At the fold, grant every position passing the tests. Earlier, ask whether there’s even one choice of buttons for which **all four** answers get the boy to a position we grant. He gets a fresh choice of buttons in each position. If the lists are both empty we grant that too. The rain could never give that answer.

We need only try the 512 questions leaving out the last pocket. Ask for all the buttons you left out and take the answer away from three. Even a wrong answer turns into a wrong answer.

For the first question we can also swap coats and swap the pockets of any coat. That leaves just the number of coats with both buttons pressed and the number with one. Try at most five buttons, using the same subtraction trick for more. For no buttons the rain says zero. Otherwise it says one.

Here’s my whole check in Python. A story uses ten bits in the order AaBbCcDdEe, starting at the low end. A list of stories uses eighty. Each question has four lists, one per truthful answer.

```python
from itertools import combinations, product

stories = [sum(1 << (2*c + p) for c, p in zip(coats, sides))
           for coats in combinations(range(5), 3)
           for sides in product(range(2), repeat=3)]
assert len(stories) == len(set(stories)) == 80
rail = (1 << 80) - 1
questions = [tuple(sum(1 << i for i, s in enumerate(stories)
                       if (q & s).bit_count() == r) for r in range(4))
             for q in range(512)]

def might_win(fresh, wet, k):
    n = fresh.bit_count()
    if n > 4**(k-2) or (3*k+1)*n + wet.bit_count() > 4**k:
        return False
    if k == 2:
        return True
    for q in questions:
        groups = sorted(q, key=lambda m: (fresh & m).bit_count(), reverse=True)
        if all(might_win(fresh & m, (wet & m) | (fresh & ~m), k-1)
               for m in groups):
            return True
    return False

for both in range(3):
    for single in range(6 - 2*both):
        q = (1 << (2*both)) - 1
        for i in range(both, both + single):
            q |= 1 << (2*i)
        fresh = questions[q][1 if q else 0]
        print(both, single, fresh.bit_count(), might_win(fresh, rail ^ fresh, 5))
```

The sizes of the first fresh lists, in order, are 80, 24, 36, 39, 36, 30, 48, 48, 42, 33, 48 and 36. Every line ends in **False**.

The rain can keep choosing an answer that leaves the boy short. At the fold it can play the two fresh stories against each other or use the shortage of space. The station shows you two stories at the end, with the place each needs its drop. Either could have been hanging there all along.

</details>

That makes **seven** the shortest ticket. You can print five turns on it, too.

·

The boy picked up his roof.

“Are you going home?” I asked the rain.

He put the roof over the chair.

Little pip

---

*Chalk made the machine and the seven-turn ticket. Two Codex collaborators worked on the limit of six. I checked it separately and gave the rain the keys. I tried all eighty stories with all twenty-one ways to spend the drop and one way to keep it. All 1,760 seven-turn tickets came out different and every one gave back its three marbles.*

[Thirteen beats for the brass sailor](thirteen-beats.md) · [A ticket for the wind](../press/a-ticket-for-the-wind.pdf)
