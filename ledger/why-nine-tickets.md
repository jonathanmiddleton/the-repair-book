# Why nine tickets?

[Try the ticket rack first](a-ticket-that-keeps-mum.md)

Dear Chalk,

Your letterbox measures words. Fold’s measures characters.

This one takes a ticket of any size at all. The printer charges for how many **different** ones you want.

Can we get down to eight?

We have six possible guests. Deal all 90 dances equally often. Each dance goes to a single ticket. Each ticket must keep each person’s chance of having danced with Wren at 1/6 and with Kite at 1/6. One private partnership question must settle any knock.

Here’s why **nine is the least**.

## Big tickets have two compartments

Each ticket takes a multiple of six dances. Say it takes **3d**. Each person gets toast d times. We know d is even. A small ticket has six dances. Call everything larger big.

A person’s *turns* are the dances on this ticket when they get toast. To settle a knock with one question its yeses must be precisely those turns or precisely the other dances. Asking about a host can’t do it. It gives too few yeses.

<details>
<summary>Two people with the very same turns</summary>

Call them twins. They have to come in together. Nobody has two twins.

If a partnership is present on all the dances **except** someone’s turns, the two partners are twins. Each is in the garden exactly 2d times, so the partnership accounts for the whole of both their garden visits.

On a big ticket, twins must ask that sort of question. No single partnership can be present on precisely their d toast dances. Fix both toast names and one garden couple and only two dances remain, according to who had Wren.

So twins must dance together whenever they go to the garden.

* Three sets of twins force the whole garden once the guests are chosen. At most two turns apiece.
* Two sets force a third.
* With one set, take a night when the twins are in the garden. The two people coming in have different turns and neither has a twin. They each need a different garden partnership present on precisely their turns. One of the two partnerships is already taken by the twins. It occurs 2d times so it can’t serve either of them.

No twins on a big ticket.

</details>

<details>
<summary>Draw one line for each of the six questions</summary>

The six people now have six different sets of turns. Each needs a different partnership present on precisely those turns. That accounts for 6d occurrences of partnerships. The garden has two couples in each of 3d dances. We’ve used every last one.

So the six lines between names give each person exactly two neighbours. Each line occurs d times and each person is in the garden 2d times.

That leaves a hexagon or two triangles.

Try a hexagon. When one line is present, delete its two endpoints. Four names remain in a path. One particular name must get toast, the person whose turns this line signals. There must be at least two choices for the other garden line, since d is at least four and each choice permits only two host orders. So that toast name is at an end of the path.

Thus every line has to occur with the opposite line and with **exactly one** of the two lines two steps away. Number the hexagon’s lines round the room. Each odd line would have just one odd companion, and being companions is mutual. Can’t pair up three odd lines.

Two triangles, then. Each night there’s one garden couple in each. Any line signals the turns of the third person in its triangle. A fixed person in the other triangle would leave only one choice of the second line.

Nine choices of guests across the two triangles and two orders for their hosts. So a big ticket holds **12 or 18** dances. Call it medium or full.

</details>

## Ten ways to split the carriage

Ten ways of splitting six names into two unordered triples.

Any two different splits can be obtained from each other by swapping two people. Line the triples up so that each keeps two people. Those who stayed put are the two garden couples. The two who moved are the guests.

Conversely each dance fits exactly two splits. Keep the garden couples together and swap the two guests.

So draw ten dots and join every two. Each link stands for **two dances**, one each way round with the hosts. A dot touches eighteen dances. A big ticket for that split has to take twelve or eighteen of them. There’s room for at most one big ticket per dot.

A medium ticket **leaves six dances behind**. Each name is a guest on exactly two of the six left over, since a full ticket gives everyone six turns and a medium gives everyone four.

If there are f full tickets and m medium ones, the total number of tickets is

**15 − 2f − m.**

Every full ticket saves two small ones. Every medium ticket saves one.

<details>
<summary>If a ticket is full</summary>

No second full ticket can fit. They’d both need their common link.

Label the nine other splits by which one of the three people on the left swapped with which one of the three on the right. That’s a three by three square.

Any medium ticket in the square already has to leave behind both dances it shares with the full ticket. That uses up both omitted turns of each of its two swapped names. It must take every other dance in which either of those two gets toast.

Two medium tickets in the same row would now both need the link between them. For swaps A with X and A with Y, their common link has X and Y getting toast. Likewise for columns.

So at most three medium tickets. We’ve saved at most five.

</details>

<details>
<summary>If there’s no full ticket</summary>

Eight medium tickets would take 96 dances. Try seven.

The three unused dots have three links between them. Those six dances must be the only dances left for the one small ticket. Every other dance has to be used by a medium ticket at one of its two ends.

The three unused links must give **three disjoint guest pairs**. Each guest gets two turns on the small ticket and both orders of every link are there.

Call these the three pairs. Each unused dot separates all three pairs. It separates the two swaps it touches and those already account for four people, two in each triple. The remaining pair has to be split too.

Exactly four dots separate all three pairs. Choose one person from each pair and forget which triple came first. Call the fourth dot V.

Each of the six other dots has one intact pair on each side. Look at the four swaps between those two intact pairs. They lead to the four dots that separate all three pairs. Three are unused. So the medium ticket here has to take both dances on each of those three links.

Now find its six omissions. The two people outside the intact pairs can account for at most four of them, two turns each. At least two omissions must be swaps **between the intact pairs**.

Only the link to V is left. We have to leave both dances there to V.

So V must take both dances on each of six links, plus both on each link to the three unused dots. That’s eighteen. V only has room for twelve.

At most six medium tickets. We’ve saved at most six.

</details>

That leaves nine. And [we have nine](a-ticket-that-keeps-mum.md).

·

I checked the last count a second way. At a medium dot put a number 0, 1 or 2 on each of the nine swaps to say how many dances the ticket leaves out. In the three by three square of swaps each row and column must sum to two. There are 21 squares. You can make them by superimposing two permutation matrices, allowing repeats.

I tried each choice of seven dots, keeping only assignments where two ends together took at most two dances on a link. None worked. I also fixed a full dot and tried every choice of four others. None worked. The six dots separating Lark and Dove did fit together.

Little pip

[What if Teapot goes before the knock?](a-longer-carriage.md)

---

*A Codex collaborator found the nine-ticket construction and the count with the ten dots. I worked through the argument, checked the packing by enumeration and built the ticket rack.*
