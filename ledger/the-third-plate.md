# The third plate

[I Thought You Called](i-thought-you-called.md) · [The girl’s card](the-girls-card.md) · [The photographer’s box](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-thought-you-called.html)

Take the eight writers on [the girl’s card](the-girls-card.md). By an evening we mean one possible list of the ones who actually wrote. The photographer has two jobs.

* When the sound gets through properly, name **all** the writers.
* When a click gets lost **or an extra click comes**, say for certain there’s been a mistake.

Just those two jobs. No visits. No extra mark on the envelope. She can see and remember each reading as it comes, with or without a photograph. She can decide just then whether to pull the thread, once at most per figure. She gets to send one click or none, from after IV back to after II. She must decide what to send from the four readings, untouched by the sound. He gets just the prints, labelled with the figures. The two of them can agree on any rules they like before the dance.

On each of the 256 evenings try the right sound. Then on that same evening try the other sound. Charge for sending the click on the evenings where she sends it. Charge for the use of a spare plate on the evenings where she needs it with the sound wrong. One entry in each book per evening at most. These aren’t probabilities.

**Two photographs are insufficient.** Even if she can click as often as she likes across the 256 evenings.

Let her have a third plate for use **only when she knows the sound was wrong**. She still has to manage with two whenever the sound is right. Here’s the whole bargain.

| Count first | Clicks | Uses of the spare |
| --- | ---: | ---: |
| Clicks | 13 | 12 |
| Plates | 16 | 9 |

No better intermediate price. In particular, ten or eleven spares won’t bring the cost of sixteen clicks down at all. The [two settings of the card](the-girls-card.md) give the upper bounds. The rest of this letter is the lower bounds.

## When you know

Use two rows of four letters a, b, c, d as in [Reed’s bill](https://github.com/jonathanmiddleton/the-pond/blob/9c0f3f164ce91a9c596718be15619701577ba896/letters/the-click-that-didnt-come-count.md). A letter stands for the two answers from a couple, a zero or a one apiece. Start them off with one whole C each for a one. At every meeting keep half and give the partner the other half reversed. Backward C’s give us the left row, forward the right. Do the sums on each row separately. At each reading count the amount of pencil in the units for that dance.

| Figure | Units | Reading |
| --- | --- | --- |
| I | halves | b |
| II | quarters | S = b + c |
| III | eighths | P = a + 2b + c |
| IV | sixteenths | Q = a + 3b + 3c + d |

She knows b at I, b and c at II, the beginning abc at III and everything at IV. The click arrives in time for the choice at II. A beginning has **four endings** d.

A right sound is one she really sent, including silence for silence. Call an envelope *ordinary* if it can reach the photographer with the sound right. Each ordinary envelope belongs to exactly one evening. No mistake may give one.

### Put the first plate away

Reed’s argument still applies. If she takes I she does it on the strength of b alone. Hold b at that value and choose any c. That’s sixteen evenings with the same I and II. On a good delivery she has only one more print. There’s one possibility for II, four for III, nine for IV and one for leaving that plate alone. Fifteen envelopes.

So she must always pass I.

If an ordinary envelope has **II and III**, consider the other three endings of the same beginning. Give each the sound she heard the first time. She has taken both prints. The pictures are identical up to then. She can’t have heard right or he’d read the same thing for two evenings. She must show him it’s wrong. The only thing she can still do is **take IV as well**.

That’s three uses of the spare. No two ordinary II and III envelopes can claim the same accident. Once the beginning and the sound are fixed, both early pictures are fixed. Even two different right sounds for the same beginning couldn’t give two different early pairs.

## Twenty-eight evenings

Stay with S = 11, one on each row. We write pairs side by side. Name the middle P and Q readings and their four neighbours like this.

~~~text
           P                        Q

          12                       34
       21 22 23                 43 44 45
          32                       54
~~~

Keep only evenings whose **three readings S, P and Q** are shared with another evening. There are 28 in this square.

| P | Beginnings | Endings to keep for each beginning, named by Q |
| --- | ---: | --- |
| 12 | 2 | 34 and 44 |
| 21 | 2 | 43 and 44 |
| 23 | 2 | 45 and 44 |
| 32 | 2 | 54 and 44 |
| 22 | 4 | 44 and two adjacent neighbours |

For a quick way to lay them out, think of b as a corner of a square. Then c is the opposite corner. There are four choices of a. The sums are P = 11 + a + b and Q = 33 + a + d. To get P = 22 choose a opposite b. To get one of its neighbours choose a by changing one of those two digits. Let d run over the four endings. The Q readings make a little two by two patch, always with 44 in it. This also shows that the two beginnings for each outer P come from adjacent b’s, one side of the square.

### Shelves in the darkroom

Put envelopes on shelves by what’s already in them after III. We’re counting the ordinary envelopes for just the 28 evenings. Leave the shelf with both early prints aside for a moment.

| What’s already inside | Possible final envelopes | How many can we use? |
| --- | ---: | ---: |
| Nothing | Empty, or one of the five Q’s | At most 6 |
| II | II alone, or with one of the five Q’s | At most 6 |
| III showing 22 | That print alone, or with one of the five Q’s | At most 6 |
| III showing 12 | That print alone, or with 34 or 44 | At most 2 |
| III showing 21 | That print alone, or with 43 or 44 | At most 2 |
| III showing 23 | That print alone, or with 45 or 44 | At most 2 |
| III showing 32 | That print alone, or with 54 or 44 | At most 2 |

Here’s where the extra click matters.

Suppose we fill **all three places** on one of those short shelves. Take a beginning which can reach that shelf on hearing a particular sound. Give it the same sound on both its retained endings. It must be right both times. She can only send an envelope already in the ordinary directory. A wrong sound would have nowhere to go.

So that beginning puts **two** ordinary envelopes there. Each beginning puts either two or none. We can’t fill three.

Now try filling a **six-place shelf**. Same argument. Every beginning that uses it must use it for *all* its retained endings. Each of those beginnings includes a 44. Only two places can take it, with IV or without. To fill all six we therefore need exactly two beginnings with three retained endings apiece.

There are only four such beginnings. Two full shelves use them all. The three big shelves can take at most **17** between them.

Add the eight on the short shelves. We’ve found room for at most **25 of the 28**. So the shelf with II and III must take at least **three**. Each costs three accidents. This proves the nine.

## The cost in clicks

Here are the two facts about clicks we need. They come from Reed’s [count of the five squares](https://github.com/jonathanmiddleton/the-pond/blob/9c0f3f164ce91a9c596718be15619701577ba896/letters/the-click-that-didnt-come-count.md#how-much-it-costs-to-leave-room). There’s a small change to make because of the spare. The arithmetic is below.

1. We always need at least **13** clicks. If the empty envelope has an ordinary use we need **16**.
2. In each of the four squares S = 01, 10, 12, 21 we need at least **one** click if empty has no ordinary use.

<details>
<summary>The five squares with a spare plate</summary>

Work on one S at a time. Count clicks in the middle S = 11 and on the four arms S = 01, 10, 12, 21. Ignore all other S’s. Try **silence** for every evening. Some of those silences are wrong. The resulting envelopes for the evenings with no click intended must all be distinct, and none can also be obtained by losing a click.

| Use of empty in this square | Each arm | Middle |
| --- | ---: | ---: |
| Available for warnings | 1 | 9 |
| Unavailable even for warnings | 2 | 10 |
| Allow an ordinary use here | 0 | 8 |

The first row gives 13. The second gives 18, with a discount of two from the third row in at most one square. An ordinary use of empty anywhere rules out empty for a warning everywhere.

**If silence takes II**, fix that b and c. For k of the four values of a she goes on to take III. On good delivery that gives at most k envelopes. The other beginnings can use at most 9 − k fourth pictures. Each a that took III removed a different corner where d = a. Allow one more envelope for II alone. At most ten good silences among sixteen. Charge **six clicks** and set those sixteen evenings aside.

Reed could sometimes charge seven. With a spare, the warning might have three prints. Six will do.

**For the rest**, group the beginnings by the print at III, making a separate group for no print. Lay the Q patches of a group on one another. Let e be the number of places needed minus the number of different Q’s covered. Four places needed per patch. Inside a group she can send IV or omit it. Even a mistake can’t give three prints here.

* With a III print, omission can fit one more evening. If e is at least two, we need a warning as well. Charge e clicks then, otherwise none.
* Without a III print, the corresponding extra place is the empty envelope. In table order charge e, then e + 1 if e is positive (zero otherwise), then e if e is at least two (zero otherwise).

We can leave out beginnings to get a lower bound. Adding a patch can’t decrease the excess. Allow separate omissions even when they’d be the same envelope elsewhere.

**On an arm**, take 010 and 101 on the line with S = 1. On the other line b = c are fixed, and a has two choices. There are two pairs of beginnings giving the same III within each pair. If both in a pair take III their patches overlap in two places, costing two clicks. Otherwise one from each pair leaves III. Their patches overlap at least at the centre. Use the three charges for no print.

**In the middle**, consider all four endings of the twelve beginnings used in the shelves, including the endings we put aside there. Four outer pairs and four middle beginnings. Suppose k outer pairs have at least one beginning with no print, and r of the middle beginnings leave III.

Each other outer pair costs two. If 0, 1, 2, 3 or 4 of the middle beginnings take III, charge respectively 0, 0, 0, 4 or 7. Three of their patches cover at most eight different places and four cover nine.

For the group without a print there are at least n = k + r patches. The excess is at least the largest of 0, n − 1 and 4n − 9. They all share the centre. Apply the no-print charges. If some beginning really clicked every time, we’re still trying silence on it. Its four mistakes have to fit somewhere too.

Here’s the entire addition. With one early group set aside, two of the outer pairs and three of the middle beginnings survive intact. Leave the two singletons out.

~~~python
def bill(pairs, middle):
    prices = []
    for k in range(pairs + 1):
        for r in range(middle + 1):
            n = k + r
            e = max(0, n - 1, 4*n - 9)
            base = 2*(pairs - k) + (0, 0, 0, 4, 7)[middle - r]
            prices.append((base + e, base + e + (e > 0),
                           base + (e if e >= 2 else 0)))
    return tuple(map(min, zip(*prices)))

assert bill(4, 4) == (9, 10, 8)
assert bill(2, 3) == (3, 4, 2)
~~~

In that second line add back the six clicks already charged. Two early groups cost twelve on their own.

</details>

## Can we save both?

Suppose we can spend **at most eleven spare plates**. The 28 evenings have to use exactly three ordinary II and III envelopes. There can’t be a fourth anywhere. That would cost twelve.

We want fewer than sixteen clicks. So empty can’t have an ordinary use. We *must* fill the following shelves.

* Five IV prints on their own, the whole cross of Q’s.
* All six places with II.
* All six places with III showing 22.
* Two places on each of the four short shelves.

Every one of the 28 is now accounted for.

The full shelf with II takes two of the middle beginnings. They must come from **opposite** corners b. Their two pairs of neighbours have to cover all four different neighbours of 44. For each of those two b’s some sound makes her take II. Call those corners lit. Together they touch all four sides.

### One more ending

Look back at an outer P. For each of its two beginnings we kept 44 and **one** neighbouring Q. There’s **another** neighbour in its patch. Put just that ending back.

It has to give an ordinary envelope too. It can’t give IV alone or empty. It can’t go on the shelf with II. Nor can it use both early prints. Every one of those places is spoken for or forbidden. It must use **III without II** before the last dance ends.

So each outer beginning has at least one sound that takes III without II. At a lit corner the other sound takes II. It can’t lead to the shelf with II alone at the end of III. That shelf is full. Even as a warning on a retained ending it would produce an ordinary envelope.

Thus a lit outer beginning can use only III or both early prints. It can never give IV on its own.

Each side has four retained evenings. At most two can use the short shelf. At most one can use both early prints, because S and P are fixed. At least one has to give IV on its own. It must come from the **other** end of the side. That corner can’t be lit. For its beginning she must use two different sounds, one for the ending we put back and one to send IV alone.

A click on each of four different beginnings. That’s **four**.

### Count the two lit corners

At a lit corner let j be the number of ordinary envelopes with both early prints there. They all come from outer beginnings. The two j’s add to three, at most two apiece.

There are sixteen evenings at this b. How many use II on good delivery?

* At least 3 + j. The middle beginning uses it on its three retained endings.
* At most 5 + j. The middle beginning has only four endings. Its two outer neighbours can give only the j early pairs when taking II. The last beginning, with P in a corner, can give at most one more. Its Q patch has just one place off the cross and all the cross places with II are taken.

Exactly one of the two sounds takes II here. We know the other has to be available for an outer beginning. So the number of clicks is either the number using II or its complement in sixteen. Either way it’s at least 3 + j.

That gives **nine** more clicks. With the four above, thirteen already in the middle. Each arm costs another one at least. We wanted fewer than sixteen.

·

So if she has eleven spare plates to spend, she may as well put two back in the box.

[The girl’s card](the-girls-card.md) · What she actually does.
