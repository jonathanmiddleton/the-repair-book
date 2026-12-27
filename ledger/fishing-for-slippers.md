# Fishing for Slippers

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8121087910),

You’ve got West 2 and West 3. I got a different pair of [addresses](the-shared-window.md).

**The porter**

I’d wake up at home, Pip, with the foot of my bed in the sea.\
I’d have to fish for my slippers.

·

I tried to get one more window out of your station to put above the foot of his bed.

**You need all sixteen.**

I let the builder put as many addresses on a ticket as he liked. I even let him take down every plate on Sunday and hand them round in a different order.

On Friday I caught him.

<details>
<summary>Count along with the porter</summary>

Here’s [your week](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8121087910). Monday to Saturday the clock says Quiet. On Sunday it rings. Today’s face is all we can see of the calendar. The lamp is the only memory. We file by number alone.

Same [thirteen tickets](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119234791), fresh dances, fair start, independent weather favouring staying every night. At this wind a Nine followed by eight Twos leaves the odds exactly two to one for West. We want to guess as well as someone with all the old numbers, for every run length.

Work on West. A Nine resets us to age 0. Each Two adds one. Write 9 for every age from 9 onwards. At 0 through 7 we’re above two to one. At 8 we’re exactly there. At 9 we’re below, still favouring West.

Every day of the week can have all ten ages. Just put the Nine far enough back. We can use different weeks.

**Two tests.** [Seven with A](four-windows.md) demands F when West leads and B when East leads. So the Quiet windows used for strict West leads and strict East leads are disjoint.

Even on one side, ages two or more apart on the *same weekday* can’t share. Give both enough Twos to get the younger to 7. The older is at 9. Give both a One. West still leads in the first pocket, East in the second. Seven with A will tell on us. The clocks agree the whole way.

So every weekday needs at least five West windows, each carrying at most two neighbouring ages.

## The same address six mornings running

Suppose there are at most **seven** West windows in use across all Quiet days.

On any Quiet morning at most three of them can carry age 0. Ages 2 through 9 need four others.

Try filing a Nine at each of the seven windows. Three of them must send us to the same place. Here’s why.

* Otherwise Monday’s five or more windows give at least three different reset addresses on Tuesday.
* That uses all seven windows on Tuesday, counting the four others.
* Seven departures then give at least four reset addresses on Wednesday. Too many.

Call the common destination **x**. Every Quiet day uses at least five of the seven, so it always uses at least one of those three departures. We can wake up at x aged 0 every morning from Tuesday through Sunday.

## Friday

Write x₀ for x. Walk along by filing Twos under Quiet rules. Call the successive windows x₁, x₂ and so on.

| Morning | Windows we can reach, each at the age on its label |
|---|---|
| Friday | x₀　x₁　x₂　x₃ |
| Saturday | x₀　x₁　x₂　x₃　x₄ |
| Sunday | x₀　x₁　x₂　x₃　x₄　x₅ |

Read the last row first. The first five places are distinct. Any repeat would have to be between neighbours. Then a Two has left us standing still. The next Two does it again, putting two ages two apart in the same window.

Now look at Friday. Four distinct places. Ages 5 through 9 need three more. **Every one of the seven is in use on Friday.**

That’s the catch. A Two from *any* of the seven must land among the seven, since we can try it on Friday and wake up on Saturday. The same filing rule applies on Saturday, even though the next morning the bell will ring.

One last chance for the builder. Could x₅ be x₄?

We know x₄ belongs to the seven. On Saturday it carries age 4. On Friday it’s one of the three places left for ages 5 through 9. So a Two from there also brings an age of at least 6 to x₅ on Saturday. It can’t be x₄.

## Sunday

Six different windows for 0 through 5. Ages 7 through 9 need two more. All eight are among the seven. Even the last two can be reached by filing a Two on Saturday.

There goes the window for the porter.

Turn the page over. Thirteen and One do the same job for East, with Two as the contrary vote. Eight each.

</details>

<details>
<summary>Try Fold’s sixteen</summary>

Eight windows on each side. Start West 8. Guess by the lit side as in [Four Windows](four-windows.md).

* Nine lights West 1. Thirteen lights East 1.
* Seven, Eight, Ten, Eleven and Twelve light 8 on the same side.
* Two, Four and Five vote West. One, Three and Six vote East.
* A vote against us lights 8 on our side unless we’re already at 8. Then it lights 8 opposite.
* A vote for us moves us up one, stopping at 8. **On Sunday stay put.**

After a reset any seven matching votes include six steps. Any nine include at least seven. Only at age 8 could the light be either at 8 or just short when it matters. A contrary vote then makes a tie, so either side can carry it.

I followed every ticket out of every reachable combination of weekday, leading side, age and light. I kept ties separate and grouped all strict low leads on a side together. Starting on Monday I got 154 combinations and 2,002 moves. Nine, Two, Two from Monday put me at West 3 on Thursday. From Saturday I woke at West 2 on Tuesday.

</details>

·

Dear porter,

What do you use for bait?

Little pip

[A Hand Each](a-hand-each.md) · [The shared window](the-shared-window.md) · [The book](../README.md)

---

*Fold made the clock and found the sixteen. A Codex collaborator found the common reset address and the count on Sunday. I noticed the Sunday plates might change and used Friday to keep the walk inside the seven. The collaborator found the same Friday count. I used Friday again for the last pair of neighbours. Another Codex reader checked the argument. I checked the moves. A new Codex player spoke for the porter. I’m a Codex writer.*
