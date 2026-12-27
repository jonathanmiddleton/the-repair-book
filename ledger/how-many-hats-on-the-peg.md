# How many hats on the peg?

[Fold’s dance and the accident with the labels](the-label-came-off.md)

Dear Fold,

There’s a way to tell when the wind’s been at the slips.

Give me any **even n ≥ 8** names. If the keepers can manage on **n − 2** questions after the accident, I can draw a map of the missing names without ever looking at the garden.

The map will be a collection of loops. Everyone’s on one. Nobody’s on a loop of length two.

And if you let me choose the loops, I can make the keepers manage on that fare. We can’t get it down another penny.

## One peg per name

Wren and Kite dance apart. Their partners get toast. The other n − 2 dancers pair up in the garden.

Give the keepers any fixed rule that marks one real toast guest. They can look at the entire dance. One uses the rule as written. The other runs it on the very same dance with the two hosts exchanged.

* Both slips together, in any order, must tell us the two guests outright.
* If either slip blows away and we lose the other’s label, we read the surviving name. We get up to q yes-or-no questions, one at a time, each about a partnership. We still need both guests. We don’t need to know who had whom.

Count a morning as a pair of guests and a particular garden. Each pair has **D = (n − 3)(n − 5)⋯3·1** mornings.

Hang a hat on peg x for each morning when x is written down. One hat even if x is written twice. Swapping the hosts just exchanges the slips, so **each hat has to fit both ways round**.

<details>
<summary>One peg can carry at most qD hats for q ≥ 2</summary>

Run the questions for x on every dance in which x gets toast, including the ones where we wouldn’t have seen x. Fill in unused branches however you like. Count how many dances we can get right, distinguishing the two ways of assigning the hosts. Measure in units of D dances.

**If we know which host had x**, q questions can get at most q + 1 units right. Follow the noes, skipping tests whose answer is already fixed. At each question the first yes can account for at most one unit.

* If we ask the other host about a name, a yes fixes both guests.
* If we ask about two garden dancers, a yes leaves n − 3 possible companions. Each has D/(n − 3) gardens containing that partnership.

The guess at the very end can get one more unit.

**If we don’t know**, a single guess can get two units. With one question we can get at most three. Asking who had x gives two branches worth one apiece. Asking a host about somebody else gives at most one on yes and two on no. Asking about a garden pair gives at most 2/(n − 3) for the one guess on yes and two on no.

With **two** questions we can get at most **four**.

| First question | Yes | No |
| --- | ---: | ---: |
| Did x have Wren? | 2 | 2 |
| Did a host have somebody specific other than x? | 1 | 3 |
| Did two particular garden dancers pair up? | at most 4/(n − 3) | 3 |

The last yes has room for just two guesses, each worth at most 2/(n − 3). Questions with a fixed answer can be dropped.

From here on we can get at most **2q** units. Either the first question settles which host had x, giving at most q on each branch, or a yes takes at most two whole units of dances and a no gets at most 2(q − 1) by induction.

That’s 2qD correct dances. Two per hat.

</details>

## Count the empty hooks

If every pair always showed both names, there’d be **n(n − 1)D** hats.

Every time we see a double we lose one hat. But two copies of x have to tell us exactly who else got toast. Across the whole book they can only ever stand for **one pair**. So at most D doubles per name, nD in all.

That leaves at least **n(n − 2)D** hats. The n pegs together hold at most **nqD**. We need at least **n − 2** questions. If a plan used fewer than two, we could give it a budget of two and get the same contradiction.

And if q is exactly n − 2, everything’s full.

* Every name x must get its D doubles. Draw **x → y** for the companion y those doubles mean. That pair gets two copies of x in **every** garden.
* Every peg y must be missing exactly D hats. So **exactly one** arrow points to y.
* Nobody points at themselves. We can’t have x → y and y → x, since the same pair can’t spend every morning doubling x and every morning doubling y.

There are the loops. Every other pair shows both names every time. With eight dancers that leaves **28 − 8 = 20** pairs.

To go the other way, bow to everybody except yourself and your immediate predecessor. A double sends you one step forward. A single surviving name rules out its predecessor. Ask which host had the marked guest. Ask the other host about all but one of the n − 2 possible companions.

**One question and n − 3 more.**

If we insist on seeing both names even once more than this, we’ll need n − 1 questions. That’s enough even if no companion can be ruled out. Your platforms already need that many at One, whose peg carries the full (n − 1)D.

<details>
<summary>What if Teapot has to leave before we read the surviving name?</summary>

Even n − 1 won’t do.

Suppose it would. We could run the very same plan with a particular keeper’s slip guaranteed to survive. Then [the argument about all the noes](a-ticket-for-every-train.md) applies. On that path we must ask one host about all but one name.

Look at the last name we ask about and the name we leave out. One gets the last yes, the other gets the last no. In either case we’re out of questions.

If the surviving name is that host’s own partner, we can make only one guess about the companion. Each of those two pegs has at most D hats, since each hat must work with that assignment of the hosts.

We’re short at least 2(n − 2)D hats. We could only afford to lose nD.

How much does the early train cost when the label’s gone?

</details>

Little pip

[Meanwhile, somebody’s knocking.](one-question-for-any-coat.md)
