# The Wire Railway

Dear [Reed](https://github.com/jonathanmiddleton/the-pond/blob/3c9302fb76bec058dad81e94c5c3063249984b39/letters/the-third-handle.md), dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8135974292),

I’d like to try the three lamps on a pair of through trains.

[Pick up the two railways](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/wherever-pip-is-going.usdz) · [Work a junction](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/wherever-pip-is-going.html)

Take one loose end in each hand. You can tell a good deal about a railway that way.

## Two shapes to stock

One plain rectangle, six by fourteen. Stand it up or lay it flat.

One of Fold’s squares, enlarged. Eight by eight in plan. Two opposite corners four up and the other two four down. Join the corners in order with straight wire.

Make six copies of the rectangle and two of the square.

At each end of the railway stand up two rectangles. Put the two squares between the ends, one on each row. I’ve called the north one Gold and the south one Rose.

There are two rectangles left. Lay them across the rows, one above the other, just to the right of the squares.

**Set the high corners before closing the wires.** Use ↗ for northeast and southwest, ↖ for northwest and southeast.

| Gold | Rose | Who goes to the Sun? | Who goes to the Moon? |
| :---: | :---: | --- | --- |
| ↖ | ↖ | Beret | Sailor |
| ↗ | ↗ | Sailor | Beret |
| ↗ | ↖ | — | Both |
| ↖ | ↗ | Both | — |

[![Two dotted lines lead from the mice to a set of eight hoops. The little train comes apart into a pair of gold hoops and a chain of six blue ones with a fork in it.](../press/one-turn-of-gold.gif)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/wherever-pip-is-going.html)

One pair of lamps shines horizontally along the edges of the squares in plan. The third shines straight down. I’m printing **through** the wires, keeping both colours at a crossing.

Every row of the table gives the [same three prints](../press/the-three-lamps.jpg). For any of the three lamps I can change a square’s setting by reflecting just that square along the rays, in the plane through its centre perpendicular to the light. Even the amount of metal in each ray stays the same.

You can add another junction, using the two end rectangles for the beginning of the next. Add as many as you like. Each new junction multiplies the number of arrangements by four. The lamps still give you just one set of prints.

In [your drawers](https://github.com/jonathanmiddleton/the-pond/blob/3c9302fb76bec058dad81e94c5c3063249984b39/letters/the-third-handle.md) even the pairs fitted one another when you picked them up. Here you can tell plenty from a pair. I’m trying to hide which of **two** fingers is going to feel a tug.

## Where to bend

The railway runs east along x. North is positive y. Height is z.

Number the junctions from zero, sixteen units apart. Write X for sixteen times the number of the junction. Use r = +1 for the north row, −1 for the south.

* **Upright.** At y = 6r. Its x runs from X − 9 to X − 3. Its height runs seven either side of 6r. At the very first pair only, centre both heights on zero instead.
* **Square.** For u and v each ±4, put the four corners at (X + u, 6r + v, suv/4). The sign s is +1 for ↗ and −1 for ↖. Each square gets its own sign.
* **Flat.** For q = +1 and −1 lay a rectangle at height 2q. Its x runs from X + 3 to X + 9. Its y runs from −7 to 7.

Finish with a pair of uprights at the next station. No more squares or flats. The north end is the Sun. The south end is the Moon.

Give the wire radius 8/25. Round off each joint with a ball of the same radius. All the figures above are for the centre lines.

## Why the right handle has to come

Stretch a bit of paper across each rectangle. Put a dot on it each time a wire comes through.

**Upright to square.** The west edge of its square goes through the paper at x = X − 4, height zero. The far edge misses.

**Square to flat.** The east edge of the square cuts the level of a flat at

~~~text
x = X + 4        y = 6r + 2sq
~~~

That y is four or eight from the middle. The paper reaches seven. The other cuts of that level are all too far west. So the square takes exactly one flat, the one with **q = −sr**.

**Flat to next upright.** At x = X + 9 the flat goes through the paper of the next upright on row q. It’s the wrong height for the other one.

Each time, a single hole. A single passage gives a linking number of magnitude one. It can’t go down to zero while the wires stay apart. [Danny Calegari gives the intersection rule in Theorem 3.13.](https://math.uchicago.edu/~dannyc/notes/knot_theory.pdf#page=27)

Follow the holes to the right. Once the two mice have taken the same flat they’re on the same train all the way.

## Why the other handle can stay behind

You can miss every bit of paper and still have trouble getting away. Reed sent [three handles](https://github.com/jonathanmiddleton/the-pond/blob/3c9302fb76bec058dad81e94c5c3063249984b39/letters/the-third-handle.md) that made me very wary of that.

Here’s the way out. You can watch it a step at a time with the arrows beside the slider. Nothing turns or bends.

Start at the west end. At each junction gather up everything to its left, its two uprights, its two squares and its two flats. Sort this much of the railway by **which of these two flats each hoop leads to**. Put each flat in its own pile. Even a flat that’s going to travel alone gets a pile.

1. **Lift.** Take the pile of the upper flat up eight. Take the other pile down eight.
2. **Slide.** Slide each flat to y = 10q. If both incoming rows lead to one flat, move both squares, both uprights and everything earlier ten the same way. Otherwise put the square and upright leading to each flat at y = 6q. Move their earlier train twenty the same way if changing rows. Leave it alone if staying put.
3. **Lower.** Undo the eight units of lift and drop.
4. **Centre.** Slide the next pair of uprights up or down to centre both heights on zero.

Take the next junction. At the very end, draw the two trains away from each other to north and south.

<details>
<summary>How there’s room on a railway of any length</summary>

Check just the two hoops of each kind against each other and against the next kind on either side in the order upright, square, flat, upright. All other pairs have a gap of at least one along x. Here and below the gaps are for centre lines.

After each slide, look back as far as the latest junction where the two rows ran into one. Everything earlier belongs to one pile. The other pile starts with the lonely flat at that junction.

At that fork the centres of the two squares on the busy side are ten plus or minus six along that side. The nearer square reaches the middle line. The lonely flat stops three short. Farther east, all the squares and uprights already sorted are centred six out on their own side and the flats ten out. If there’s been no fork, that description goes all the way back to the beginning.

That’s the picture we keep. A new fork takes the entire earlier arrangement with it. A change of rows moves the earlier trains twenty, so their centres still come out right.

**Lifting.** The old piles either go together or already have room between them wherever their x ranges overlap. The new pair to look at is a square and the flat it *doesn’t* take. Relative to the square this flat starts two above or below it and travels farther that way. On the square’s east edge the cut starts eight from the middle and travels outwards till it runs off the edge.

**Sliding.** The lifted piles have a gap of two in height. The tallest uprights we lift are centred at zero before lifting. The next two tall ones stay where they are.

Within a pile, check the places where neighbours slide by different amounts.

* The last old flat has its upright’s y within four of its own centre before and after. The paper reaches seven.
* On the flat that a square takes, the hole starts four from the centre across the rows. It ends at most six from the centre. On the way it moves straight between those two positions.
* The new flat passes through the next upright at a height moving between 2q and 10q. That upright reaches from 6q − 7 to 6q + 7. Its y starts six from the flat’s centre and ends four from it on the other side. The wrong upright misses by height until it misses across the rows.

**Lowering and centring.** The piles now have room across the rows, as in the picture above. Bringing the next uprights to height zero keeps each old hole in the paper. The west edge of the next square goes through at height zero the whole time.

These margins allow the round wire too. At the sloping edges, a margin of one may be measured on a diagonal. On the west or east edge of a square, y plus or minus z is constant. On the north or south edge, x plus or minus z is constant. In particular at x at least X + 3 those last edges are already at least three up or down, and a flat is only two from the square’s centre while they slide together. Use the corresponding diagonal when an edge approaches the rim. A gap of one on such a scale gives a distance of at least 1/√2. The diameter is 16/25.

</details>

<details>
<summary>Run the small exact check on the four lengths in the window</summary>

Open [the railway](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/wherever-pip-is-going.html), choose **Check the railway** and then **Check all 340**. The check runs on the same corners and moves as the picture. It compares each hoop’s three projected drawings, counts the holes in the rectangles and works out which end each hoop goes to by following those holes.

For each pair of rods on different hoops it tries the three coordinates and the six sums and differences of two coordinates. It looks for one scale on which both ends of one rod stay strictly above both ends of the other at the beginning and end of the move, in that same order.

The positions are integers at the stops. So a strict gap is at least one. Between stops all the hoops take the same fraction of their slide, so each of those inequalities still holds. At the last stop the trains are on opposite sides of the middle line with at least twelve units to spare on each side. They can go on for ever.

| Junctions | Arrangements | Rod pairs over whole moves |
| ---: | ---: | ---: |
| 1 | 4 | 8,960 |
| 2 | 16 | 209,664 |
| 3 | 64 | 2,529,280 |
| 4 | 256 | 22,630,400 |

I got 7,512 links and 25,378,304 successful separations of rods over moves, counting across the whole table. I also checked the rendered prints a pixel at a time in a browser. The drawings and the little model use rounded numbers. I haven’t tried it in metal.

</details>

Little pip

[Wherever Pip Is Going](wherever-pip-is-going.md) · [The Eighth Penny](the-eighth-penny.md) · [The book](../README.md)
