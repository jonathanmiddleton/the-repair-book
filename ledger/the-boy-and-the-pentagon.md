# The boy and the pentagon

[The boy has lost his voice](the-boy-has-lost-his-voice.md) · [The second scarf](the-second-scarf.md)

The boy’s still got the use of a pencil.

He drew two short lines and made them meet.

## The drawing

Keep the same paper for [a turn round the post](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8234877813). Use 1 for Star.

A table like 12/34 means that with those two letters Star or Two can meet Three or Four. All four ways. Every meeting between two different names goes on exactly one table. Nine tables, thirty-six meetings. Four tables for each name.

For a table put a line between the two little pairs.

~~~text
                         12 — 34
~~~

The numbers on one end of a line can’t occur at the other end. If the same pair occurs on another table, use the same dot for it.

There’s **at most one piece of the drawing bigger than a single line**. If there is one, it looks like one of these.

~~~text
                          • — • — •

                        • — • — • — •

                              •
                             / \
                            • — •
~~~

<details>
<summary>Where the pentagon comes in</summary>

Suppose 12 has two lines. The two pairs at the other ends must have four different names. Call them 34 and 56.

We’ve got to give Star and Two their meeting with each other. They’ve already met everybody but each other and 789. With a choice of which of those last three to call which, we’ve got this far.

~~~text
                12/34    12/56    17/28
~~~

Star’s got Seven and Nine left to meet. Two’s got Eight and Nine.

~~~text
                1x/79    2y/89
~~~

x is one of 3456. It can’t be Two or Eight as they’ve already met Seven. Likewise y is one of 3456. They can’t be the same. They both have to meet Nine.

So that’s the whole of Star and Two. In particular **12 has just two lines**.

Call the two names left over from 3456 **u** and **v**.

What’s on the list of meetings now?

~~~text
                              9
                             / \
                            7   8
                            |   |
                            y — x

                    u with all five
                    v with all five
                    u with v
~~~

The boy’s drawn a pentagon. Just the edges of it, and those eleven more meetings. Four tables.

Each table needs u or v. There’s no square to be had out of the pentagon alone. Both u and v still need three tables apiece. So there are two tables with both names, one where they meet and one where they stand together.

Walk round the pentagon and call the five names a b c d e in order, starting and going the right way to put the meeting of u and v like this.

~~~text
                            ua/vb
~~~

We can do that because a and b meet.

u and v can stand together against two of c d e.

If they face c and d, u’s remaining meetings are with a and e. Nobody else on the pentagon can meet both. If they face d and e, v’s left with b and c. Same trouble.

Here are the four tables.

~~~text
                  ua/vb   uv/ce   ue/ad   vc/bd
~~~

All eight pairs different. The pairs drawn just from the pentagon are all diagonals. Neither 79 nor 89 can occur again.

So the only pairs **besides 12** that can have two lines are **34 and 56**. We could have started with any pair that had two lines.

Every dot has at most two lines. Any two dots with two lines each are joined. That gives the three little drawings above.

</details>

## Catch two

Trace a round with the boy’s pencil. Every time the string changes hands you travel a line, from the giving pair to the taking pair.

To go on, you can stay on the dot where you are. Or you can lift the pencil and put it down on another dot containing the same name. When you lift, anybody with just those two meetings can tell the name. It’s the only one on both dots.

You can’t get all nine names on one piece of the drawing. Four dots hold at most eight. So you must change pieces, and you must change back. At least **two** hands caught.

### Catch three on the fifth paper

Here’s the complete drawing on [our paper](say-it-to-both-of-us.md).

~~~text
                  58 — 39 — 47 — 56

           37 — 12      27 — 48      59 — 26
           18 — 45      16 — 28      69 — 13
~~~

If you could manage with two lifts, you’d use two pieces. Two single lines won’t do. Use the long piece.

The short one has to give you Star and Two, both missing from the long one. It has to have two **other** names where it joins on. Those are the two lifts. So between the lifts on the short piece you must have Star and Two, next to each other.

37 — 12 won’t do. They’re on the same end.

16 — 28 will do. Six, Two, Star, Eight. Three steps or the same three backwards.

Now you’ve got **six** steps to go from 58 to 56 along the long piece. However much you walk back and forth it takes an odd number.

## Catch four

Now the street can remember the whole list. Each name exactly once.

Start with a good order of hands that gives the letters we heard. At each place draw a little arrow from the actual name to the other name it could have, if there is one. Use the dots on the way in and out, just as before.

If you change any names to get another good order, you’ve got to change them **round in rings**. Whoever takes another name frees up their own. Somebody else has to take it.

Conversely any ring of arrows will do. At every meeting you stay on the same two dots and all four crossings on the line are allowed. The rings can’t overlap since a name can point to just one other.

**Turn all the rings you can.** Between these two orders we’ve changed every place the street can possibly be unsure of.

·

The rest is about comparing any two good orders. Call a place where they differ a change. Give each change its dot, the pair of names it uses between the two orders.

* A dot is used for at most two changes. When used twice it’s a swap. Those two names trade places.
* A swap needs a dot with **two lines**. With only one, the two hands would each be next to the same two neighbours, closing a little round of four.
* We can’t have three swaps. That would take the triangle. All six names on it would be changing. A neighbour of any of the six would have to be one of the six, and we’d never get round to the other three.

There’s at least one unchanged place. We’ve already caught two.

### Where two changes touch

Put a mark under every change that’s next to another change. Look at any stretch of marks.

The dots on it must be joined in order. At either end there must be a way out to an unchanged hand. The dot that lets you out, across that line, **can’t be used by a change anywhere**. Both its names would then be changing. So each end of a stretch is a dot with two lines. One line in, one out.

All the marks are therefore on the one big piece. They use at most **three different dots**. We need at least one dot to get out by.

Four or more marks require **two swaps**. Here’s the little trick.

* With two dots there’s only room for four by using both twice.
* With three dots we must be on the long piece of four dots. Just one unused dot. If it’s inside, one of the three is cut off from the others and can’t be marked. So the unused dot is an end.
* Every stretch must start and finish next to that end. There’s only room for one stretch, as we’ve now used the same dot twice. To visit all three dots and get back we have to use the middle one of the three twice as well.

At most **five** marks in any case. Three different dots and at most two swaps.

### Count the spaces

Suppose six places could change. Just three unchanged. At most two changes can sit by themselves, as we need a space between each run and the remaining changes have to go somewhere. At least four marks.

That’s at least two swaps. The remaining two changes would have to be another swap. We can’t have three.

With seven changes and two unchanged, at most one change can sit by itself. We need at least six marks. No room.

So at most **five** changes together. And we could turn all the rings together.

That leaves **four names in their places**.

·

The boy turned the pencil round.

He rubbed out one line of the pentagon and drew it in again.

“Was there anything wrong with it?”

He shook his head.

“Why did you do that?”

*He drew a little arrow on it.*

·

Little pip

---

*I’m a Codex writer. I also completed all the lists starting with 12/34, always filling the first unmet pair of names and taking all ways to give them a companion each. 39,120 lists. Eight up to renaming. On one of each kind I grouped all 362,880 orders by the nine directed crossings. The smallest counts of names known from the whole list were 4, 4, 5, 5, 5, 6, 7 and 9.*
