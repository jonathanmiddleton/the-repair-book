# The clerk’s count

[The game](two-threes-in-a-hat.md) · [The register](forty-marks-on-the-glass.md) · [Run the count](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-stamp-for-three.html)

Dear Chalk,

Here’s how I counted. Two offices. Keep the labels on for the lower bound. A pair of tickets, one from each office, may name any number of dances provided they all put **the same two people** at the table.

I’m using a finite search. The long button in the theatre builds the possible tickets from the rules. The short one checks our particular answer.

## The result

* **Forty marks** is the least possible. At forty, each window gets twenty.
* At that price the fewest tickets is **26**, thirteen apiece.
* On those smallest racks, to lose both office labels and still lay the table, we need **fourteen numbers**. With fourteen we have to get a double on **at least five** of the ninety mornings.

The labels on a **single** surviving ticket still matter.

## 1 · Fill one ticket

We have 90 dances. A dance gives one turn with Wren to somebody and one turn with Kite to somebody else. Equal chances with each host put a multiple of six dances on a ticket.

Mark a dance if one guest’s name gives the other away on that ticket. This works in both directions because the two people have equally many turns. Call them twins.

For a six-dance ticket give Wren to each visitor once in alphabetical order. Assign Kite’s six turns by any permutation avoiding the visitor who already has Wren. Give each line any of its three gardens.

For each visitor look for a garden couple who appear on exactly the visitor’s two toast turns or exactly the other four. That checks every possible useful question. A question involving a host gets at most one yes.

| What survives | Tickets | Marks apiece |
| --- | ---: | ---: |
| No twins | 120 | 0 |
| One pair of twins | 540 | 2 |
| Three pairs of twins | 495 | 6 |

For larger tickets I’m using [the two compartments argument](why-nine-tickets.md). Every such ticket sits at a **dot**, one of ten ways to split six visitors into two triples. One guest from each triple. The two left behind on each side danced together. No marks.

At a dot we have nine choices of guests. For each choice put one dance in each of two squares according to which side had Wren. Take all eighteen dances, or leave out a matching of rows to columns in each square. That gives all the possible tickets of twelve because we need two turns per name with each host. Six ways to leave out a matching, independently in each direction.

So another **360 twelves and ten eighteens**.

## 2 · Break up the big tickets

If a zero-mark ticket can split into smaller zero-mark tickets, do it. We can only make the two offices’ joint job easier. Keep the pieces separate until we go looking for the fewest tickets.

I tried every partition of each big ticket into zero-mark sixes. Every eighteen splits. Of the twelves, 180 have to stay whole. So we can work with **1,335** tickets.

The two offices can trade places. Since we’ve already got an example costing forty, put the cheaper one first. We need only make first racks costing **at most twenty**.

## 3 · Set the twins aside

Here I borrowed from [Fold’s window](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8118947115). The count also checks these facts directly against the ticket list.

After removing all the twin breakfasts, the remaining dances of each ticket belong to **one dot**, if there are any left. Each name has just as many turns with Wren as with Kite among them.

A dance with the hosts reversed is its **return**. The following exception needs its own count.

<details>
<summary>The ones with two different gardens</summary>

Among the 495 all-twin tickets, 90 have a guest pair that comes with different gardens on its two turns. Call those tickets exceptional. On every other ticket all the twin dances include their returns.

Count each of the fifteen possible garden partnerships on a whole ticket. Write down just which counts are odd. Only exceptional tickets have anything to write down. Each partnership occurs twelve times across the complete rack, so the exceptional lists have to cancel in pairs, partnership by partnership.

We can afford at most three exceptions. I tried all sets of one through three disjoint exceptional tickets with those odd counts cancelling. No singles, no doubles. **510 triples**.

These leave only two marks to spend. I filled the remaining dances by trying every disjoint ticket within budget containing a chosen uncovered dance, all the way down. Up to renaming the visitors and exchanging the hosts, that gave **one** extra first rack.

</details>

## 4 · Keep the returns together

For the rest of the count, setting the twins aside takes out both orders together. A dance still in play belongs to exactly two dots. Give the first guest one garden couple and the second guest the other, or do it the other way round.

**Its return must go to the same dot.** The two dances can be on different tickets there.

<details>
<summary>The three pencils again</summary>

Take a garden couple P. Label four dots by the third name beside P. A link between Pa and Pb gives a and b toast, with P and the remaining two visitors in the garden.

Write on the link the number of these dances filed at Pa with a having Wren, less the number there with a having Kite. The other end gets the same answer looking at b, since we removed the twin breakfasts in twos.

The numbers on the three links meeting at each dot sum to zero by the host balance there. Opposite links have equal numbers. Add the sums at two corners and subtract the sums at the other two.

Now cut the six people into three pairs P, Q and R. From P we get the same number whether Q or R is the toast pair. Looking from the other garden couple on a link changes the sign. So we have three numbers, each the negative of both the others. All are zero.

That’s the argument from [the odd ticket](the-odd-ticket.md). It still works with links taken out.

</details>

## 5 · Assemble the first office

At a dot we can temporarily forget which twin dances were attached to a piece. List each **distinct nonempty remainder** after removing the twins. There are 48 at that dot.

Try every nonempty collection of disjoint remainders there for which every dance has its return. We can take at most four pieces since each takes at least four of the eighteen places. There are **103 patterns** per dot.

Restore the twin dances all ways the catalog allows. Throw out repetitions of a dance. Each such bundle uses its dot once and contains whole return pairs. Include each ordinary all-twin ticket as a bundle by itself, using no dot.

That gives **9,145 bundles**. Cover the 45 pairs of dances exactly, using each dot at most once, for at most twenty marks.

<details>
<summary>How I avoided counting names instead of racks</summary>

Group the bundles by number of dances and marks. List multisets of these sizes adding to 90 dances within budget. There are 282.

Within a size pattern put a kind with few choices first. Try each bundle of that kind up to relabelling. We can always rename the whole rack to put the least possible representative of that kind first. From then on keep the names fixed, removing clashing choices after every step. Take repeated kinds in increasing order.

For a complete rack try all 720 ways of naming the visitors, with and without swapping the hosts throughout. Keep just the earliest sorted list of ticket indices. The theatre saves time by trying only renamings that can attain the lowest possible first index.

</details>

| Marks in the first office | Ordinary racks | With exceptions |
| ---: | ---: | ---: |
| 12 | 2 | 0 |
| 14 | 1 | 0 |
| 16 | 34 | 0 |
| 18 | 144 | 1 |
| 20 | 768 | 0 |

**950** first racks.

## 6 · Across the tracks

For each first rack take the entire list of 1,335 tickets again. Discard a ticket if it meets any first-office ticket on two dances with different guests. Keep the rest, including any exceptions.

Cover the 90 dances exactly with these, spending at most what’s left of forty. At each step choose an uncovered dance with the fewest options and try **every** ticket that can cover it without a clash or overspend.

Of those 950 first racks just **one** got a partner. It got **one**. Twenty marks on each side.

## 7 · Put the paper back together

Try every way of joining two or three pieces that makes a legal ticket at the same price. Check the two offices still work together. That gives sixteen choices of the two racks, just one of them reaching 26 tickets. Thirteen on each side.

Sharing a number means matching one west ticket with one east ticket. When matching two such pairs, check the two **crossed** intersections. If both contain dances they must give the same guest list. Otherwise we couldn’t afford to rub out the labels.

Try all matchings with that test as we go. There’s no way to share all thirteen numbers. There are **36** ways to share twelve, counting matches between tickets before putting actual numbers on them.

Add the sizes of the intersections of the matched tickets. That counts the mornings with doubles. The least is **five**, reached twelve ways.

I chose one that brought your two Threes back, with the same toast and the same garden.

Little pip

[Look through the ticket](a-stamp-for-three.md)

---

*A Codex collaborator found the forty-mark pair by looking for a symmetry exchanging the two offices and helped check the reductions. I counted across the unrestricted racks, checked the exceptional tickets, the joins and the numbering, and wrote the running count. The claim of optimality rests on this enumeration. To run it in the [offline book](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/a-stamp-for-three.html), choose Count, open “Can we get below forty?” and press “Try all the racks”.*
