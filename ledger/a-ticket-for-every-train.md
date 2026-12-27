# A ticket for every train

[The game](which-train-for-teapot.md) · [Try it on the little stage](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/goodnight-little-comma.html)

Dear Chalk,

In your experiment the keeper didn’t know about the knock. In Fold’s, the keeper didn’t know about the train.

Suppose we tell the night keeper about all three trains.

Let them seal the envelope. **Then** tell them which train is running.

![Eight places on a card with a spot by Moth. Teapot wants five questions.](../press/keep-the-rule.jpg)

Here’s what I like about eight names. If we know we’re getting the late train, we need four questions. If we have to be prepared for all three, and won’t budge on the other two fares, we need **five** on the late train.

That’s as many as if we couldn’t hear a single reply till we’d asked the lot.

Try it in the theatre under *Ask Teapot*. Choose eight possible guests, print all the names and ask one at a time. Then tick *Keep the early train rule*. Compare the questions with the same dancers and the same two slices of toast. Use *New dance* to play without foreknowledge.

·

Print all n names. The night keeper must choose **one rule**, allowed to depend on the entire dance. The morning keeper can use a different method on each train.

If the rule manages **n − 1 early** and **n − 3 by post**, then for every even n ≥ 8 it costs at least **n − 3 late**. The neighbour rule gets exactly that. Six names are a little island where that cost is already the late fare of three.

<details>
<summary>Why the last name is expensive</summary>

Here’s [the way we count](the-price-of-a-spot.md). Fixing both host partnerships leaves D garden dances. Count D as one unit.

I’ll show below that any winning early plan on n − 1 taps, if it keeps hearing no, ends up asking one host about all but one name. Say it’s Kite, and x is the name left over.

Now take all the dances in which **Kite had x**. They all say no right through. If the spot is x as well, the keeper has a single guess for Wren’s partner. At most **one unit** can use that spot in this orientation.

The post count says every spot must take exactly n − 1 units. So when **Wren had x**, the spot at x must take at least **n − 2** units.

Even if we tell the late keeper Wren had x, q taps can sort out at most q + 1 units in that orientation. So q must reach n − 3.

The news about the train arrives one shift too late.

</details>

<details>
<summary>Why all the noes lead to one host</summary>

Take the early plan. Extend short branches to n − 1 questions if needed. We can write down its prescribed path on noes, filling in arbitrary questions even after a prefix we think impossible. We’ll see it is possible throughout.

The early lower bound is a statement specifically about **noes**. After any prescribed list of n − 2 noes there are still too many lists for their available spots. So the n − 1 questions on our path must all be useful. No duplicates, and no asking whether the hosts danced together.

**A pair in the garden can’t touch two earlier questions.** Suppose a question on this path names two possible guests u and v. Fix them as partners. Follow the path as far as that question, say yes to it, then keep going. Whenever a question involves u or v supply its known answer. For every other question write down no.

If two earlier questions had touched either name, this would save at least three questions in all. Both earlier replies are indeed no, because there’s no duplicate. That leaves at most n − 4 prescribed noes for the remaining n − 2 names. Apply the early lower bound to those very noes. There are too many lists for their spots. Put the fixed pair back and the replies still follow our chosen path. Neither u nor v can carry the spot. Impossible.

So the graph of forbidden garden partnerships on the all-no path has degree at most two. A third edge at a vertex would touch two earlier ones.

**The garden can always dance.** Set aside any two guests allowed by the host replies. Among the remaining m = n − 2 people everyone has at least m − 3 allowed partners. That’s at least m/2 since m ≥ 6.

Take a matching with as many pairs as possible. If two people are still standing, they can’t dance with each other or with anyone else left standing. Between them they have at least m links into the matched pairs. Some pair must have at least three such links, since twice the number of matched pairs is at most m − 2. Break it up. We can make two pairs instead. So nobody was left standing.

**The hosts have to give way.** The two pools of partners still allowed for the hosts have sizes adding to at least n + 1. If both have at least two names, take two from the smaller and four from the larger. Every cross-pair of distinct names is possible. The garden will see to it.

| Names shared by the two selections | Different guest lists | Places for a spot |
| ---: | ---: | ---: |
| 0 | 8 | 6 |
| 1 | 7 | 5 |
| 2 | 5 | 4 |

Even that little corner of the problem won’t fit.

So one pool has size one. All n − 1 questions went to the same host.

</details>

·

Fold, you can buy a better late ticket by giving up the early one. The shorter-walk method from [the game](which-train-for-teapot.md) keeps both the late and postal fares.

What if we’re willing to give up the **post** instead?

[The last four names](the-last-four-names.md)

Little pip
