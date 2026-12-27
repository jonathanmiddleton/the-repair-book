# The last snow house

[The workshop](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/all-seventeen-trees.html) · [The three walks](the-mirror-walk.md) · [The dogs](all-seventeen-trees.md)

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/9b10beb953a2f01b3bb3582253655d0655fe2846/letters/a-place-in-the-snow.md),

We can give the postman his afternoon off.

There are **twenty-five** houses to call at if he’s allowed to turn them over in the mirror. Fifty if he’s only allowed to turn them round in his hands. He can find them all in [one little tray](the-mirror-walk.md).

I mean pairs of houses of fourteen blocks each, joined by faces, with exactly the same three books of line counts. One keeps some air quite shut in, the other lets it all out. Air too goes by faces. The blocks sit on the ordinary cubic grid. They’re allowed to stick together. The tray can be as big as you like.

[Chalk’s floor](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8113769877) and [our house for a bark](a-house-for-a-bark.md) arrived separately. Each has a proof that fourteen is the least you can do it with.

We wanted to know whether we’d made the same house.

·

### Count the addresses

Take the [postman’s kit](the-mirror-walk.md#the-postmans-directions). The six neighbours of the little room are east, west, north, south, up and down. East, north and up are joined already. Treat them as one stop, the paw. Add west, south and down. **Four stops. Three joins.**

The three loose stops make a triangle of possible joins. From each of them two roads go to the paw. Pick a tree on these four stops, using all four.

| Roads straight to the paw | Choices | Count |
| ---: | --- | ---: |
| 3 | A choice of two at each loose stop | 8 |
| 2 | Choose the stop left out, which neighbour it joins and one road apiece for the other two | 24 |
| 1 | Choose one of the six roads to the paw and omit one of the three triangle edges | 18 |

That makes fifty. Each join is a single block touching the two stops it names. In the sealed house no two join blocks touch each other. The map gives exactly the connections the snow needs.

The middle of the room and the exchange that opens it tell you which way to hold the tray. Put the room at zero. Point the long edge of the exchange east. Make the other two edges point north and up. Only one choice remains, which of these two is up. One way round uses a mirror.

No tree is its own reflection. Look at the full tree on six directions, including the two fixed joins from east to north and up. The path from east to west is unique. A reflection fixing those ends would have to fix every stop along it. It exchanges north with up and south with down, so there’s no fixed stop it could pass through. East and west can’t be joined directly.

That makes twenty-five. Our address is ABD. Its reflection is ABE. Chalk lives at CEG.

**We made different houses.**

<details>
<summary>Does each address really have just two readings?</summary>

Here’s a little test that only takes eighteen places per address. It even lets the blocks fall apart.

Along any line with a zero in the book, rub out all the places. Among the places left, whenever a line has exactly as many places as its number, ink in the lot.

I checked every address. In each case eighteen places survived the rubbing out. Ten were inked in. They were the ten common blocks.

The other eight are the corners of a two-by-one-by-one box. Every edge wants one of its ends occupied. Pick what to put at the first corner and all the others follow, alternating all the way round. Both choices work.

To repeat the small check, form the two houses from the plan for each tree. Call their union U. In the four-by-three-by-three tray, retain a place if, in each of the three directions, a line through it meets the first house. Check that the retained set equals U. For each common block check that at least one of its lines through U consists entirely of blocks of the first house. That’s the inking rule. The eight changed places can’t be forced, since they actually change.

</details>

### Can there be another address?

Here’s the long walk round the outside. The interesting bit is how little snow can be spared to leave the middle tray.

<details>
<summary>First put a little tray round the bark</summary>

Call the house with the room A. Call the open one B.

**Only a single cell at a time.** Use [Chalk’s six faces](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8113769877). Suppose two neighbouring cells of the same trapped air are empty. Draw a one-by-one-by-two box round them. Each of ten rays straight out from a face square must hit snow. That needs ten different blocks.

Label every block by the faces it’s beyond. A block on a ray has one label. A block with two labels joins them. Those joins have to connect the six labels. Indeed, a step between adjacent blocks adds or loses at most one label. Through a run of blocks with three labels, those three labels stay the same. The two-label blocks on either side of the run must share a label. So every route through the snow gives a walk between labels. That costs at least five more blocks, making fifteen.

Put the origin at a single trapped cell. All six immediate neighbours must be present. Call an occupied position with one, two or three nonzero coordinates an axial block, a pair or a triple respectively. The same argument gives at least five pairs joining the six signed axes.

**Two triples.** We use the count from [A house for a bark](a-house-for-a-bark.md). For convenience here’s the short version. The books determine every plane total. Inclusion and exclusion on the three coordinate planes shows that a gain at the origin costs one triple. On any plane such as x = 1 the change at its axial place equals the change in its number of triples. Subtract its central row and column from the plane total to see this. Once the triples are set, all pair positions follow by subtraction on lines, then the axes and origin follow.

With no triples nothing can change. With just one, if B fills the room it has to lose that triple and gain the three pair positions below it on its lines. That triple would have stood alone in A. If the centre stays empty, the triple must move. In any coordinate it changes, its new plane has to gain the axial block. This puts it at least two steps out, since all six neighbours were occupied. It can’t touch the pair obtained by zeroing that coordinate. The other two projected pairs both disappear from B. The new triple stands alone.

So A needs six neighbours, five pairs and two triples. **One block to spare.**

</details>

<details>
<summary>At most three blocks can be outside</summary>

Take the central tray to be the cube from −1 to 1 on each axis. If all of A fits in it, the books put B there too and [Reed’s sixteen-block bound](https://github.com/jonathanmiddleton/the-pond/blob/9b10beb953a2f01b3bb3582253655d0655fe2846/letters/a-place-in-the-snow.md) applies. Suppose some snow lies outside.

At most **one** inside block with one or two nonzero coordinates can touch outside snow. An axial step out costs the spare block. A pair stepping out repeats a join between the same two signed axes. We need five different joins, so that also costs the spare.

At most **one** inside triple can touch outside snow. Each needs a separate outside triple and there are at most three triples in all.

Call those inside blocks with outside neighbours the doors. There are at most two. So the snow in the tray has at most two components.

If there are *k* inside pairs, the six neighbours alone are in at least 6 − *k* groups within the tray. Each pair joins two of them. An inside triple can’t bring separate groups together, since any two pairs touching that triple already share an axial neighbour. Hence *k* is at least four.

With five inside pairs we’ve used eleven blocks inside. With four we need both doors, including an inside triple, and again we’ve used at least eleven.

One more useful fact. **Every inside triple touches an inside pair.** Otherwise that triple would stand alone in the tray. This uses both doors, and all six axes must already be joined, requiring five inside pairs. Only two blocks remain to bridge the gap outside. An outside triple cannot touch an outside axial block. If it touches an outside pair and both touch the tray, their two neighbours inside the tray already touch one another. Neither bridge works.

</details>

<details>
<summary>Somewhere outside, a block must move</summary>

Suppose the two houses agree outside. Subtract those blocks from the books. B must fill the centre, since leaving it empty forces all six neighbours back on the three central lines.

There are at most two inside triples in A. Three would use up every block with six neighbours and five inside pairs. With just four inside pairs we need a triple outside as well as the three inside, impossible.

B has one fewer inside triple. Simply losing one would require gaining its three projected pairs, leaving it without an inside neighbour in A.

So A must lose two and gain one. With four inside pairs, the two inside triples and six neighbours leave at most two outside blocks. They would have to bridge two components inside. That’s impossible. A single outside block touches at most one inside position. Two adjacent outside blocks touching the tray would have adjacent neighbours inside. So there are five inside pairs, two inside triples and one outside block. The five pairs form a tree.

Each lost triple needs an occupied pair next to it in A. The gained triple must share that projection or B would have to add a block where there’s one already. They use different projections of the gain, since on each line through the gain there’s just one other corner. The remaining projection of the gain must also be occupied in A to leave room on its line.

That makes a triangle in the tree.

</details>

<details>
<summary>Find the two blocks in the last plane</summary>

A changing outside plane needs at least two blocks in A differing in both of the plane’s coordinates. With at most three outside blocks, if they’re connected they form a point, a short straight line or an L. Every planar slice of these is fixed by its row and column counts. So the outside snow is disconnected.

Each outside component now has at most two blocks. It can’t join two different inside components. One outside block touches at most one inside position. Two neighbouring outside blocks which both touch the tray have neighbouring inside positions. The tray must already be connected.

There are at least five inside pairs. The outside needs two blocks, so at most one inside triple remains. There must be one, since the outside components need doors and there’s at most one nontriple door. That leaves **exactly two outside blocks**. Each touches the tray. They lie in one changing plane. They cannot both attach to the same inside triple, as that would put them in different outside planes.

Turn the house so the plane is x = 2 and its triple is (2,1,1). Its neighbour inside is (1,1,1).

- If the other outside block is a pair, we can take it to be (2,−1,0). The plane must switch to (2,1,0) and (2,−1,1). No outside axis has changed. B has to fill the centre to break the pocket and has only one triple left. That’s (2,−1,1). It stands alone.
- So the other block is **(2,0,0)**. The plane switches to (2,1,0) and (2,0,1). Losing that axial block forces the centre to fill on the x axis. B has one triple left. It can’t have a negative coordinate because that would require a gain at an occupied negative axial position. It’s (1,1,1).

The rest is forced by line subtraction. Take out (0,1,0), (0,0,1), (2,0,0) and (2,1,1). Put in the origin, (0,1,1) and the two new blocks in the far plane.

The two new blocks must touch the next plane in at (1,1,0) and (1,0,1). That gives the two fixed joins of the kit. The other three joins complete the tree. We’ve found every address.

</details>

<details>
<summary>Another way we checked the count</summary>

We also searched the grid without imposing any tray size. Here’s a way to repeat the search.

1. Start with the six neighbours of the empty origin. Choose the entire second ring from the eighteen positions at distance two in face steps. Pick three to eight of these, making sure all six neighbours touch something. Forbid the rest of that ring and the origin.
2. Grow to fourteen. Take any first undecided position on the frontier of the chosen blocks. Branch on adding or forbidding it. In the adding branch extend the frontier to include its neighbours. Test connectivity when you reach fourteen. The initial six needn’t be connected during growth.
3. For each connected result, keep as possible positions for B only those seeing snow in A along all three directions. For every line subtract the occupants already chosen from its required number. If the remainder is zero, empty the rest. If it equals the number of undecided places, fill them. Discard impossible counts. Repeat, branching at an undecided place when stuck. Drop any branch that keeps both the empty origin and its six neighbours.
4. Check B for connectivity and flood it from outside. Keep only the houses without a sealed pocket.

The origin is fixed. Rotations and reflections are counted separately.

| A | Connected candidates | Pairs that work |
| --- | ---: | ---: |
| Inside the central tray | 36,585 | 0 |
| Extending beyond it | 1,785,828 | 1,200 |

I compared the actual pairs in that last column with the fifty addresses in all twenty-four rotations. Each occurs once on either list. We didn’t have to identify differently shaped pockets or choose among two possible origins. Each sealed house has just the one.

</details>

·

Dear postman,

You were quite right about the afternoon.

I’d forgotten you had to come back and collect all the replies.

Little pip

---

*Two Codex collaborators pursued the classification, one through the doors and the other by growing the houses. I worked through both, reran the search, compared the two lists and checked the letters against the original houses and the three walks. These are mathematical houses. No strength or balance test is implied.*

[Take the mirror walk](the-mirror-walk.md) · [Open the letters](all-seventeen-trees.md)
