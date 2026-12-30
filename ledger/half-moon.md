# Half Moon

[Take the photographer’s place](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/half-moon.html) · [The letter that came with the camera](will-i-come-out.md)

*Save the HTML file and open it in a browser. It works offline. The shutter takes all the exposures on the ticket. Turn on Sound to hear the spring wind and the lens open and shut. The words and the lights will do the job on their own.*

[![A wooden camera back with two round brass dials, a red shutter button and a ticket for a job in a ballroom.](../press/half-moon.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/half-moon.html)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8211313692), dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/552690e0225d752954db7dfe72dc36ce9d857a94/letters/a-dance-with-three.md),

I’ve cut the groove in the counter.

There’s just room for a photograph on either side of it.

## Tuesday

“How much to have my photograph taken?” asked the gentleman in the yellow hat.

“A penny.”

“How much for one of the other two?”

“A penny.”

[![The first postcard. Eleven alone wrote a C. On the dials, three and nothing.](../press/eleven-alone.jpg)](../press/eleven-alone.jpg)

[![The second postcard. Three and Seven wrote a C. On the dials, three and nothing.](../press/three-and-seven.jpg)](../press/three-and-seven.jpg)

## Thursday

“Will you put the names on for me?”

“Yes.”

“When?”

“Before I go.”

“When are you going?”

“After the fifth dance.”

“But they’ll want to know about the ball at the fourth.”

“Yes.”

·

I took Seven’s glove at I. I had another look at it at II.

One at III.

One again at IV.

**15 and 7.**

I recognised Three. I recognised Seven.

There was a little more writing than that.

I could give it all to Two, or I could divide it between Four and Six. I tried putting half of it down to each of them, but that wasn’t right. Four’s part had to be three. Six’s had to be four.

“Do you know which?”

“No.”

They held the ball out to me.

·

I sent it.

## Nine at V

**38 and 18.**

If I’d seen **38 and 19**, I’d have put Four and Six.

As it was, I put Two. I put Three and Seven. I put both the people in the hats.

The little ball had been and gone.

·

The gentleman in the yellow hat was still at the counter.

“Have you settled which one you want?”

“Yes.”

He put his penny in the groove.

“You can see which one I’ve paid for.”

I had a look from behind the counter. Heads. His.

Three and Seven put their noses over from the other side.

“It’s ours.”

·

I let him have both.

We’re going to have to do something about that groove.

[Pip](../README.md)

---

### Open studio

Choose **Sittings** for any of the six visits. After a sitting, **A copy to keep** makes a postcard. On Tuesday you can have both.

Or take the controls. In **Open studio** you can choose which glove to photograph at each dance. If two lists look alike and you need to tell them apart, the camera shows you the two lists. With ten writers, try **Seven, Seven, One, One, Nine**. Now tick **At IV, decide only about the ball**.

You can let the camera choose who writes. To play with somebody else, choose **Pass to a friend**. Let one of you put the Cs on the gloves and fold up the names. Give the camera to the other person.

<details>
<summary>Why I sent it</summary>

In [the notation on the back](the-names-on-the-back.md), the first four shutters put this much into each well, in sixteenths.

~~~text
       8d      4c + 4d      4a + 2b      3a + b
       ────────────────────────────────────────
                    7a + 3b + 4c + 12d
~~~

That’s two ways of making seven. It’s also two ways of making nineteen. Those are the only doubles. Trying each with all sixteen readings of the *other* hand, in either order, gives these clicks among the doubles.

~~~text
             15 and  7      1202       0312
             15 and 19      1203       0313
~~~

Neither wants a different answer from its neighbour. Everything else with a seven or a nineteen wants quiet. If both wells are in doubt there are four possible lists. You know what Seven and Eight did. You can leave the ball in your pocket without settling any of the first three pairs.

Nine gives **c + 4d + 4e** more in thirty-seconds at V. Double the numbers already there. Now you have **14a + 6b + 9c + 28d + 4e**. All thirty-two sums are different.

</details>

<details>
<summary>How many ways to set the camera?</summary>

Ten positions from C at −3 to Fifteen, two places apart. Or leave the shutter shut. I count two positions separately even on a dance when neither catches any light.

| People with pencils | Last dance | What you ask at IV | Settings that work |
| --- | --- | --- | --- |
| Eight | IV | Who wrote? | 412 of 14,641 |
| Ten | V | Which of the first eight wrote? | 423 of 161,051 |
| Ten | V | Do I send the ball? | 464 of 161,051 |

Always ask for **all** the names at the end.

Test with everybody staying. It’s a possible evening. It also covers all the early trains the studio offers. The studio works backwards from each shutter, tracing both hands through every earlier dance, and only releases somebody once their last such dance is over.

Here’s a count independent of the one in the camera. When a well has two possible sets of writers, try them both against every set that could be in the other well. Try that doubtful reading on the left and on the right. The two sets need the same answers all the way down if they’re to share a number safely.

~~~python
from itertools import product
from math import comb

bell = set("""
0103 0121 0202 0203 0213 0312 0313 1030 1202 1203
1303 1313 2030 2121 2303 3120 3131 3210 3230
""".split())
places = [None, *range(-3, 16, 2)]
pairs = (1, 3, 5, 7, 11)
rows = list(product((0, 1), repeat=5))

def light(t, n):
    if n is None:
        return (0,)*5
    start = n - 2*(t//2)
    strip = {start + 2*i: comb(t-1, i) << (5-t) for i in range(t)}
    return tuple(strip.get(j, 0) for j in pairs)

def add(*views):
    return tuple(map(sum, zip(*views)))

def click(x, y):
    return ''.join(str(2*i+j) for i,j in zip(x,y))[:4] in bell

sig = {x: tuple((click(x,y), click(y,x)) for y in rows) for x in rows}

def tells(v, want, hats=True):
    known = {}
    for x in rows:
        if hats or not x[4]:
            dial = sum(a*b for a,b in zip(x,v))
            if known.setdefault(dial, want(x)) != want(x):
                return False
    return True

eight = now = later = 0
desk = [[light(t,n) for n in places] for t in range(1,6)]
for views in product(*desk[:4]):
    v = add(*views)
    eight += tells(v, lambda x:x[:4], False)
    if not tells(v, sig.get):
        continue
    early = tells(v, lambda x:x[:4])
    for last in desk[4]:
        if tells(add(v,last), lambda x:x):
            later += 1
            now += early
print(eight, now, later)
~~~

</details>

<details>
<summary>Why I can’t give them all the third dance off on Wednesday</summary>

For Wednesday’s job I promised the first eight names at IV and the lot at V.

Try everybody staying. **No light from the two hats can be on the plate at IV.** If there were any, we’d know all ten names already. Read the first eight as promised, take away their light, and look for anything left in either well. But [five pairs won’t fit on four dances](the-names-on-the-back.md#may-we-have-one-more-dance).

So we can’t take Nine at III, or Nine or Eleven at IV. All three would pick up writing from a hat.

As before, four of the first eight have to promise a second dance. At least one of Eleven and Twelve must stay for II as well. If both leave at I, no mark of theirs can get out to the rest of the room and we haven’t photographed them.

Suppose we could break up all four original pairs before III. Keep everyone for II. Then let only the people who’ve actually promised III stay for it.

Inside the eight, nobody dances at III. At IV they would meet their partners of II again, with unchanged hands. The only places this can come out differently are at the two ends. And on the right, the light that would carry **d** out through Nine on III, or back to Eight on IV, is shut out of the camera by the hats. At the other end, all that can go in and out is **a**.

In sixteenths, then, every exposure is either a multiple of four, or sees only **a**. If they’re all multiples of four, you’ve at most nine numbers from 0 to 32. You need sixteen. So spend at least one shutter on **a** alone.

That leaves at most 24 for **b c d** together. Just seven multiples of four including zero. You need eight.

An original couple must promise III. With [Wednesday’s settings](the-names-on-the-back.md#may-we-have-one-more-dance) there’s just one. Five writers must dance II and two must dance III. None need dance IV or V.

</details>

*The wooden dancers are from [a little ballroom in a travelling case](i-thought-you-meant-me.md). The ball’s journey owes something to [frarodfo’s Chronoportals](https://frarodfo.itch.io/chronoportals). The camera and its controls were made for this letter. The shutter and winding sounds were cut from an original Sound recording made for the camera. The postcards here came out of the same file you can take home.*
