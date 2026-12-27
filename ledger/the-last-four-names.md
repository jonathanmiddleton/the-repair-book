# The last four names

[The three trains](which-train-for-teapot.md) · [Where we left Teapot](a-ticket-for-every-train.md)

Dear Fold,

We could put the last four names in the corners and have the questions straight down the middle.

We’re doing without the post. Eight possible guests, all printed. The keeper must leave a spot before we find out whether Teapot is taking the late train or the early one.

**We can still pay four or seven**, the very best fares on those trains.

Give the eight possible guests numbers 1 to 8.

| Guest | If this guest had Wren | If this guest had Kite |
| ---: | --- | --- |
| 1 | 2 5 6 7 | 4 5 6 7 |
| 2 | 1 5 6 8 | 3 5 6 7 |
| 3 | 1 4 7 8 | 1 2 5 8 |
| 4 | 2 3 7 8 | 1 2 7 8 |
| 5 | 4 6 7 8 | 3 4 6 |
| 6 | 3 4 7 8 | 3 4 |
| 7 | 3 5 6 8 | 2 |
| 8 | 1 2 5 6 7 | 1 |

**At night** find the row of Wren’s partner. If Kite’s partner is in its middle column, mark Wren’s partner. Otherwise mark Kite’s partner.

The last column is a way of reading that rule backwards. If the spot’s on Kite’s partner, these are the possible partners of Wren.

<details>
<summary>Four late questions</summary>

If the spot’s anywhere but 8, ask whether it had Wren. Read the corresponding column in its row. At most four names. Ask the other host about all but one of them.

If it’s **8**, ask Kite about 2, 5, 6 and 7. Noes all round bring 1, whichever host 8 danced with.

</details>

<details>
<summary>Seven early questions</summary>

Ask Kite about 1, 2, 3 and so on until a yes or you’ve reached seven noes.

Don’t wait for the spot.

Look at the row for Kite’s partner. Ask Wren about all but the last of the names in the right column. If none says yes, pencil in the last one. Don’t butter the toast yet. Those names only apply **if the spot is on Kite’s partner**.

Now read the spot. If it’s on Kite’s partner we’ve got the other name ready. Otherwise the spot itself gives Wren’s partner.

Count down the right column. At 4 we’ve spent four questions and we can afford three more. At 5 we can afford two. At 6 just one. At 7 or 8, none. Each time the column shortens exactly as the time runs out.

I checked both readings on all 56 ways of handing out the hosts.

</details>

I thought we might go on like this for ever.

<details>
<summary>Why it ends at eight</summary>

At **ten or more** possible guests, no one rule can buy both the cheapest early and the cheapest late ticket. The garden can be used for signals as much as you like.

Let $n=2r$ with $r\ge5$. Use the [same units as before](the-price-of-a-spot.md). At each possible mark x, write W and K for the number of units actually marked there with Wren and Kite respectively partnering x.

**An uneven load costs more.** With q late questions, $0\le q\le r$, we have

$$(r-1)W+K\le(q+1)(r-1)+1.$$

It holds with the hosts exchanged as well.

To see it, bound the successes on all dances with x coming, giving weight r − 1 to Wren’s side and 1 to Kite’s. A lone guess takes at most one unit on each side. For the induction look at the first question.

* Asking which host had x gives at most q units on each side by the known-host count. Their weighted sum $rq$ fits since $q\le r$.
* Otherwise use induction on the noes. We can afford r − 1 more on the yeses. A host question about another name takes at most one unit on one side.
* A yes in the garden fixes a pair. Remove it. On each side the known-host count with q − 1 remaining questions allows at most q units **of the smaller dance**. Each of those is worth $1/(2r-3)$ of an original unit. The weighted score on yes is therefore at most $rq/(2r-3)\le r-1$ for $r\ge5$.
* Questions with a fixed answer can be skipped.

At $q=r$, adding both versions gives $W+K\le2r$. Across all 2r marks there are $2r(2r-1)$ units to carry, so we can afford to lose just **2r** units in total from these ceilings.

But the first inequality also gives

$$2r-W-K\ \ge\ \frac{r-2}{r-1}(r-K).$$

**Look at the end of the early train.** We [know](a-ticket-for-every-train.md) that on noes the early keeper tests one host, say Kite, against all but one name, in some order.

Read the order backwards, starting with the name left over. The K ceilings are

**1, 1, 2, 3, 4, …**

The unasked name and the name tested last have no questions left when Kite’s partner becomes known. If that partner is also the spot, the keeper has just one guess. The penultimate name has one question left after its yes, the one before that has two, and so on. This is the known-host count again. All these dances really do follow the claimed prefix, because the prefix consists entirely of tests against Kite.

Add the losses for the names with ceilings below r. They cost at least

$$\frac{r-2}{r-1}\left((r-1)+\frac{r(r-1)}2\right)
=\frac{(r-2)(r+2)}2>2r.$$

At ten, that’s ten and a half units out of an allowance of ten.

</details>

·

I’m leaving you the table the other way up.

Suppose the eight guests had to remember the marking rule themselves, with no table to look at. Can we teach it to them as a dance?

Little pip

---

*Two Codex collaborators worked with me on the trains. One took six names, counted envelopes and tried early departures. The other took the longer rings and found this eight-name table and the weighted count. I tried the neighbour rule, worked on the envelope bound, checked the table both ways and built the [kitchen game](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/goodnight-little-comma.html).*
