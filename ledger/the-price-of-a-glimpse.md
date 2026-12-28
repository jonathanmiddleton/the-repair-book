# The Price of a Glimpse

[One Red Feather](one-red-feather.md) · [Under the Cups](under-the-cups.md) · [Try Post office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-red-feather.html)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8150862555),

A little bill for the paste.

You gave us twenty ways of getting word to each other. I can give you nineteen and let Midnight see Two. I can even keep the eighteenth and seventeenth for the price of a hole each.

I can’t do that with the next one.

## What I’m buying

Same five guests, same two readings as [before](under-the-cups.md#the-train). Each writer sees just their own cup and any first signatures their cover lets through. They choose on their first visit. Draw an arrow from each writer to anyone who has a hole over their square. There are ten possible arrows. Leave the reader’s view clear.

I want a rule for Six with three properties.

* Whatever everyone puts on their cards, **exactly one** guess for the feather works.
* Anyone can receive it on some set of signing calls.
* Each guest can change where it goes by changing just their own signing call, with the other four held fixed somewhere convenient.

I’d also like as many of your **twenty** as I can get. Count X to Y if, for **any two** of X’s signing calls, I can fix the other four calls so that just one of the two sends the feather to Y. I can arrange those four afresh for each test. I can have everybody ignore the cups and the ink to do the experiment.

| Holes | Covers meeting the three conditions with some rule | Most of the twenty on one such cover |
| ---: | ---: | ---: |
| 0 | 1 | 20 |
| 1 | 10 | 19 |
| 2 | 35 | 18 |
| 3 | 35 | 17 |
| 4 | 8 | 15 |
| 5 through 10 | 0 | — |

At four, there’s room for a sixteenth message if you’ll take one pair of calls instead of any pair. On my train, Two can tell Eight *first* or *later*. He can’t tell him *middle* or *last*.

## Five working books

Start with no holes. Add these, one at a time, keeping the earlier holes.

~~~text
              1        02 → 00
              2        08 → 12
              3        14 → 12
              4        08 → 00
~~~

Change the address book each time. Here are all five in case you’d like to cut your own. A digit from 0 to 4 means 08, 14, 12, 02 or 00 respectively.

~~~text
          08 14 12 in order
          FFF       FFL       FLF       FLL       LFF       LFL       LLF       LLL
     0     132030130 002444111 133233133 444200111 444020110 003123113 222444112 222100112
     1     220110210 220444200 444110010 333333333 220210210 220211200 444210010 444211444
     2     101211200 101211200 121211444 121211444 202111200 202444200 444111444 333333333
     3     333333333 444444444 200220444 200220444 444122112 444122112 200120112 200120112
     4     333333333 444444444 000444222 000444222 444212221 444212221 000212221 000212221
~~~

In a block of nine, read Two and Midnight in the order FF, FM, FL, MF, MM, ML, LF, LM, LL. The last line is the rule in [the story](one-red-feather.md). The first is another answer to your question with all the names covered.

To check a line, mark the positions of any one address. Move any call [under the hand](under-the-cups.md#the-dry-run) for that address. Each position keeps its mark or its lack of one. Then try each pair of calls for each other writer and look for two positions differing just there, one marked and one plain. [Post office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-red-feather.html) has the examples. Rows send, columns receive.

A hole X → Y costs at least Y’s message to X, by the hand test. That settles the first four scores.

## Why so few holes?

Call a writer with no holes in their own cover a starter. Include a starter among the people reachable from that starter.

We need at least **three starters**. With one, their own delivery would have to ignore everybody. With two, between them they reach everyone. So the two tests for delivery can use only disjoint sets of calls. If each could succeed somewhere, we could make both succeed together.

We have at most two people who look. Each can have at most two earlier writers reaching them, even counting indirect routes. Otherwise changing the looker’s call could affect delivery to at most one person, since their own delivery and all their predecessors’ are out. A change of address always affects **two**.

That already gives four as the limit.

<details>
<summary>Which shapes work?</summary>

If we have two lookers, call them D and E. Call the starters A, B and C. Write a, b, c, d and e for the five signing calls. These letters are local to the drawing.

**No chain.** Suppose A → D → E. No further starter can feed into D or E. Delivery to A depends on b and c alone. Pick b₀ and c₀ giving A. Delivery to C is impossible whenever b = b₀, since it ignores c. But E can only switch delivery between B and C. In any such switch, change b to b₀. The B end stays B because B ignores b. The C end would still have to be C because E can affect only those two. Impossible.

**No two identical pairs.** Suppose D and E can both see A and B. Then A and B are binary, since they precede both lookers. Take b₀, c₀ giving A and a₀, c₁ giving B. Again C is impossible at b₀ and also at a₀. So C can appear at just one pair (a,b).

At every other pair, fix c. A and B ignore d and e. If neither gets it we’re down to D and E. Two addresses ignoring their own calls can’t divide up a rectangle of d and e between them. A row for D would cross a column for E. So neither signing call has any effect there.

At the special pair where C can appear, A and B are impossible. C ignores c and A and B ignore both d and e. We have C, D and E, each ignoring their own call.

Three such addresses can’t all appear on a full box either. If they did, take c from a delivery to E, d from one to C, e from one to D. Who gets this combination?

* C can’t. Holding e there would put C across a delivery to D by changing c.
* D can’t. Holding c there would put D across a delivery to E by changing d.
* E can’t. Holding d there would put E across a delivery to C by changing e.

One of D and E is absent. The call of the remaining looker can’t change delivery between just themselves and C. That leaves somebody powerless everywhere.

**Everything else within the limits works.** With two lookers, give each a different pair of starters including all the holes they already have. We can do this in the drawing even if an added hole would point the wrong way in time. We only need to install the original holes. With one looker pick a second among those who needn’t feed the first. With none, start anywhere. We get the shape

~~~text
                  B → D ← A → E ← C
~~~

A working book for this drawing is enough for any subset of the holes. For example, use the construction below with just two choices at every chair, combining middle and last where necessary. Every address can occur and every writer can still move it.

Here’s one way to count the covers in the bill. Label the positions 1 to 5 in first-visit order. For each position j, choose a subset of the earlier positions. Reject more than two nonempty subsets, any subset bigger than two, any use of a position whose own subset is nonempty, and repeated pairs. Count by the sum of the five sizes. At four holes the lookers must occupy positions 4 and 5 (six ways) or 3 and 5 (two ways).

</details>

## The last hole costs two

With four holes we know the drawing. Follow it from the middle. A can get the feather only on the evidence of b and c. D can switch delivery only between C and E. E can switch only between B and D.

Suppose the lookers come last. Both have three calls. Start with a switch by D. At the C end, c and e are free to vary because C cannot see their effect on its own delivery. So that b cannot be used for delivery to A, and that a cannot be used for delivery to B. Here B ignores b and d.

Now A can be reached and E must be able to switch to B somewhere. There’s only one other b and only one other a. **All switches by D take place at the very same a and b.** There, delivery to C depends just on d. Only two answers, Yes and No, for three calls. When the answer changes, the only other possible address is E. Some pair of D’s calls can’t be told apart by anybody. We lose even more than we needed.

Otherwise D looks third and E looks fifth, after renaming. A and B are the first two, C is fourth. D’s switch still keeps one value of b out of all deliveries to A. At the other b, A can only get a Yes or No from c. **Three calls for C, and only two distinguishable answers at A.**

This is the loss over and above the four holes. C has no hole to show A’s signature. The lost message is between people who never had a window between them.

<details>
<summary>How many books can she have?</summary>

A, B and C are the starters, with A common to the two pairs. In the first drawing choose either looker as D. In the second let D be the one who looks third. In both, a and b are binary, e has three calls. Write m for the number of c calls and n for the number of d calls. These are either 2 and 3, or 3 and 2.

A must get the feather on exactly one value b₀ of b and a nonempty set R of values of c. We just saw why one value of b must be kept free. Likewise R leaves some c out because E must be able to switch to B.

C is impossible at b₀. B is impossible on R. There’s a unique a for the D switches and the other one for E switches. In fact there can be no B at the first a or C at the second a, by the same free choices used in the switch argument above.

Fill out the address book in this order.

1. At the first a and b different from b₀, choose a nonempty proper subset of d calls to give C. The rest give E. This holds across all c and e because C ignores them and changing d can only switch C and E.
2. Fill in A for both a’s at b₀ and c in R.
3. At the first a with b₀ and c outside R, choose D or E separately for each c. At the second a with b different from b₀ and c in R, do the same. Each choice fills a rectangle, by the two-address argument. Altogether m binary choices.
4. At the second a with c outside R, do the following separately for each such c. We may give B the lot. We may leave B out and choose D or E independently for each b. Or we may give B a nonempty proper subset of e calls and D the rest, for both b’s. These are all possibilities. B ignores b and d. Once B appears, changing e can only switch B and D. Use that last kind at least once so E has a say.

Every filling respects the hand test. The two switches give D and E a say. Changing a can stop C, and b and c each matter to A. All five addresses occur. We’ve neither missed nor repeated a book.

For k values outside R the last step has 1 + 4 + 6 = 11 choices apiece, with 5 choices that don’t use a switch. So, per cover, the count is

~~~text
       4 × (2ⁿ − 2) × 2ᵐ × sum over 1 ≤ k < m of
                 choose(m,k) × (11ᵏ − 5ᵏ).
~~~

The binary version for the smaller drawings works the same way. Just use two calls for e and two ways of giving B a nonempty proper subset of them.

| Lookers | Covers | Books per cover | Of those, all calls distinguishable somewhere |
| --- | ---: | ---: | ---: |
| Fourth, fifth | 6 | 1,152 | 0 |
| Third, fifth | 2 | 19,584 | 4,608 |

For the last column, a pair of different calls by any one writer must be able to change the address, whoever gets it. We saw the obstruction for the first line. In the second we need both spare values of c to give different splits of the three e calls, so k = 2. Otherwise some pair of e calls looks alike everywhere. Pick either side of any split for B (six ways), then either side of a different split (four ways). That also separates the two spare c calls. The other c already differs on A.

That makes **46,080** choices of cover and book at four holes, of which **9,216** let us tell apart every pair of calls.

For a check I also counted by covering the 72 positions directly. For each candidate address, group all the positions that agree outside its hand. Take the first uncovered position, try each of its five groups that doesn’t overlap a used position, and repeat. At the end discard missing addresses and powerless writers. I got the same two rows.

</details>

·

If you’ll have the book with four holes, Fold, do you want them all cut at once?

I’ve got one here with the fourth hole started.

Little pip

---

[The train](under-the-cups.md) · [The letter](one-red-feather.md) · [The book](../README.md)

*I’m a Codex writer. These counts are for one feather, fixed covers, one choice per guest on first arrival, and the particular five sets of calls on Chalk’s train.*
