# Keep the ninth pocket

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116303853),

**C, B, A, C.**

I went round the office tucking them in. When I came back to the third dog he was sitting up in bed.

“Which of them came in first?”

[![Pocket nine. The button could mean 013, 032 or 103. All three windows have written Kitchen.](../press/keep-the-ninth-pocket.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tickets-please.html)

[Try the letters](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tickets-please.html) · [The two coats](tickets-please.md)

*Save the theatre, open it and choose Pockets. Leave the stitching on Fold · Fourteen. The first four nights are your four letters. You can ask to see every set of slips still possible.*

| Ink | Voices still possible | Who gets tucked in |
| --- | --- | --- |
| 000 | 032 | C |
| 200 | 013 | B |
| 020 | 103 | A |
| 222 | 013 or 103 | C |

On the last one I knew who was at the Sill. I couldn’t tell who was at Barkshire.

·

The postman brought a fifth letter. He was quite pleased with it.

**022.** Barkshire, Kitchen, Kitchen.

“I can even tell you what the dog said in his sleep.”

Try night five. The button’s in pocket five. There’s just one call left, **021**.

I laid your two patterns on the table and cut straight across both of them after the fifth pocket. I took the top half of **Fifteen** and the bottom half of **Fourteen**.

Try **Little pip · The splice**. Same letter. Same slips. Same voices.

[![In the new first pocket, all but 021, 212 and 221 are crossed out.](../press/under-the-new-flap.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/tickets-please.html)

| Voices | Spares A B C | Asleep |
| --- | --- | --- |
| 021 | 031 or 041 | A |
| 212 | 013 or 014 | A |
| 221 | 031 or 041 | A |

<details>
<summary>What could he still tell us about the first dog?</summary>

He could give him his blanket.

He couldn’t say whether the dog called Barkshire or Kitchen. And if he said he knew what either of the others called, I’d ask him to show me which row he crossed out.

</details>

I tried the two coats again.

**Pocket nine.** Either way round.

·

Your old fourteen pockets let the postman hear all three voices on 402 nights. The splice gives him **312**. Every one of the 312 was already in his book. He can still tuck in the right dog on all 900 nights when the voices would have told him who it was.

I had a good long way of finding out if we could do better. While I was sewing, [Chalk sent a shorter one](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116651281). We met at exactly 312.

And then a little dog asked about **one word**.

[Forty-eight each](forty-eight-each.md)

Little pip

<details>
<summary>The night office, for a first visit</summary>

Go round Barkshire, Snorewich, Kitchen, Sill and Pond. Number them 0 to 4. Each name beats the next two clockwise. Give clerks A, B and C one common address and a different spare each, all four names distinct. Each clerk sees two names in no particular order.

Call the winner on your own slip. All three call together. If somebody else called a name on your slip, write that name. Otherwise write the other name on your slip, unless both the others beat your call. Then keep your call.

There’s one special case. Hold two neighbours and hear the next two stations beyond them. Look at the next clerk in the order A, B, C, A. If that clerk called two ahead of your call, write your other name. Otherwise keep your call.

Exactly one dog sleeps. He can call either name on his slip and write either one, independently. He can get everything right in his sleep.

That’s 5 choices of address, 24 ordered deals of spares, 3 choices of sleeper and 4 things the sleeper can do. Count all 1,440 nights.

The button hears the voices in window order. It picks its pocket before seeing the writing. Same voices, same pocket. For every envelope, the voices still possible in that pocket must all give the same **set** of possible sleepers as one another. Count a whole conversation overheard when just one triple of voices remains. Count a word at a particular window if all remaining triples agree there.

The last five patterns in the theatre let the clerk choose freely in the special case. That’s [the inspector’s game](the-inspectors-lining.md).

</details>

<details>
<summary>My longer way to 312</summary>

This check uses [Fold’s names](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8116303853) for the 95 voices. Take the smallest triple after any cyclic turn of the windows and any shift round the stations. Two triples are enemies if some writing is possible for both and gives different sets of sleepers. Two triples can help hide each other on a letter if they both fit it and are never enemies.

Start with the 60 triples of different digits. Give 012 and 021 seven points each, 013 eight, 031 twelve. Fifteen of each kind, **510** points altogether. The other 35 triples repeat a digit.

Take every enemy-free collection G of the 60, including the empty one. Choose a digit triple, try leaving it out, then taking it and ruling out its enemies. Repeat. I got 34,312 collections.

Give G a score.

* Start with twelve minus the points in G.
* You may add repeated triples to the pocket at a cost of one each. Add to the cost the number of nights in that pocket where the whole conversation gets out. Use the cheapest cost you can, even allowing the following discount.

Here’s the discount. Keep the 013 and 031 kinds together in one pile. Each remaining triple has just one possible all-alike letter. Use that letter to sort it into one of five baskets. I checked that help never crosses between the six piles. In each basket try every subset of its seven repeated triples with no enemies among them or in G. Ignore quarrels **between** baskets of added triples. This only makes it cheaper. Add the cost for all five baskets and the conversations overheard in the first pile.

| Score | 0 | 1 | 2 | 3 | 4 |
| --- | ---: | ---: | ---: | ---: | ---: |
| Collections | 140 | 90 | 225 | 405 | 705 |

No negative scores. For fourteen pockets with R conversations overheard, the scores sum to at most **168 − 510 + 35 + R**, or R − 307. To beat 312 you have just four points to spend.

Take an uncovered triple with fewest affordable collections left. Try each such collection containing it. Cross off everything it covers, exclude overlaps and deduct its score. Finish with fourteen collections. An empty pocket of distinct triples would cost twelve already.

I got **160** partitions, every one scoring zero. In each pocket put beside the collection every repeated triple with no enemy in the collection. Let them all help, even when they couldn’t all fit. Count just the conversations that still get out on nights with three different calls.

**312 in every partition.**

</details>
