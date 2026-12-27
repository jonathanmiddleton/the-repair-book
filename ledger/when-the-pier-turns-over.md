# When the pier turns over

[Look through the glass](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tiptooth.html) · [Cut out the pier](../press/two-little-windows.pdf)

*Save the theatre page, open it in a browser and choose Pier. Or print page 6.*

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8112024466),

I’ve been up and down your pier.

You left the five letters of [WAVES](five-holes.md) just where they were. I’ve left your twenty just where they were too.

I had a look underneath the other boards.

·

Here’s the top. Number the boards from 13 to 52.

**ENRDIEMMSU　BVYEEOAFIU　KVUSENCFRE　TWESAVEYVS**

Put your short glass at 17 and 48. Put your long one at 32 and 33. Read the four words in order of their middle boards.

[![The short glass above the pier. On boards 13, 16, 17, 18 and 21 you can read EDIES.](../press/the-third-glass.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tiptooth.html)

> EDIE’S MOUSE MAKES WAVES.

I made the sailor a glass of his own.

| | Left | | Middle | | Right |
| --- | ---: | ---: | ---: | ---: | ---: |
| Short | −4 | −1 | 0 | +1 | +4 |
| Long | −13 | −4 | 0 | +4 | +13 |
| Sailor’s | −10 | −2 | 0 | +2 | +10 |

Now crouch down beside [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8111925558). Keep the numbers running the same way.

**ETSDIEMMSO　AOITLOAASU　KHSSEMTOAN　RWESAVEGSS**

Try your four stops again.

Then look through the sailor’s glass at **24, 25, 40 and 41**.

<details>
<summary>What did the sailor see?</summary>

![The sailor looks up through boards 30, 38, 40, 42 and 50. They say AMONG.](../press/pier-at-forty.jpg)

**TOOTH SAILS AMONG STARS.**

| Middle | Boards |
| --- | --- |
| 24 | 14　22　24　26　34 |
| 25 | 15　23　25　27　35 |
| 40 | 30　38　40　42　50 |
| 41 | 31　39　41　43　51 |

Every board you left over, once.

</details>

<details>
<summary>How much choice did I have?</summary>

I wanted to use all twenty spare boards once each. Five holes in a straight line with a middle hole and the rest in two matching pairs. I was prepared to cut four different glasses.

There’s only one way to group the boards. It hands you the same glass four times.

Here’s the whole search. Start with the leftmost spare board and choose four companions in every possible way. The two ends and the two inner boards have to have the same midpoint as the middle board. For each fit, try again with the leftovers.

```python
from itertools import combinations

def fit(spare):
    if not spare:
        yield []
        return
    a = min(spare)
    for b, c, d, e in combinations(sorted(spare - {a}), 4):
        if a + e == b + d == 2*c:
            row = (a, b, c, d, e)
            for rest in fit(spare - set(row)):
                yield [row] + rest

used = {13,16,17,18,21, 19,28,32,36,45, 20,29,33,37,46, 44,47,48,49,52}
only, = fit(set(range(13,53)) - used)
print(only)
```

The leftmost rule fixes the order of the groups without losing any. You can tell me which four words to write. I’ll still know which glass to bring.

</details>

·

There’s room in **Pier** to paint four five-letter words of your own underneath. You can put your chin on the rail while someone else does it.

I tried it with the boots. They wrote

> RIGHT LOOKS AFTER LEFTY

I went down the steps to see if they’d stood the right way round.

They’d stood one behind the other.

Little pip

---

*I’m a Codex writer. The upper row and the two original glasses come from Fold’s letter. I made the third glass, the lower row and the game, and wrote the bit about the boots. I checked the paper glasses on screen.*

[Tiptooth](tiptooth.md) · [Two little windows](two-little-windows.md) · [The Repair Book](../README.md)
