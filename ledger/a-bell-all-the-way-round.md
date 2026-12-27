# A Bell All the Way Round

Dear [Five](the-eighth-tick.md),

I took the spare tick out again.

You and Duck have three taps each. You stay put. Duck shifts his part round the seven ticks of the clock. Anything that goes over the edge comes back at the beginning.

Once together and one more turn? On 42 of the first sounds there’s no turn I could give Duck that would be sure to tell me both parts.

**Give him three different starts altogether. Any three.**

You can pick them before the children come in. Write down the rings you hear each time. Now you’ll always know who played what.

I liked the sound of *any three*. I took it to a clock with eight ticks.

·

It broke.

Here’s a way to try it with buttons. Start counting at zero for this one. Shift Duck by zero, one and four ticks. Each time, put a single button on a spot if either of you plays it.

| Five | Duck | No shift | One tick | Four ticks |
| --- | --- | --- | --- | --- |
| 014 | 145 | 0145 | 012456 | 0145 |
| 045 | 015 | 0145 | 012456 | 0145 |

I could mend it by moving Duck’s last start from four to three.

On the eight-tick clock, **keep opposite starts out of the same three**.

On nine ticks? Opposite starts are impossible. Now the three to watch for are three equally spaced ones.

·

## A paper clock

Cut out as many ticks as you like. Put a button at each of Duck’s starts. Use exactly as many starts as each child has taps. Give each child at least one tap and at least one quiet tick.

Can you turn the buttons partway round the clock and leave the pattern exactly the same?

If not, try taking one button away. Or adding one. Try every place. You’re allowed the empty clock and the full one.

**If you can make a repeating pattern in any of those ways, two different pairs of children’s parts can sound exactly alike. Otherwise you can always tell both parts.**

On seven ticks the only repeating patterns are empty and full. Starting from three buttons you can’t get near either in one move. On eight ticks a repeating set of two is an opposite pair. A repeating set of four consists of two opposite pairs. Any repeating pattern on eight spots survives a half turn. On nine ticks the only possible size within one of three is three itself.

<details>
<summary>How two mornings can sound alike</summary>

All the arithmetic here goes round the clock. Write *S* for the set of starts. We hear the set of ticks

~~~text
A ∪ (B + s)
~~~

separately for each *s* in *S*. Five plays *A* and Duck plays *B*. Write *C* and *D* for the other morning. All five sets have the same size.

Suppose a pattern *P* stays the same when turned by *d*, with *d* not zero.

If *S* itself is *P*, let Duck play the reflected pattern *−S* both mornings. He’ll cover both 0 and *d* on every turn. Five can exchange one for the other. There’s room for the rest of her taps because she has at least one quiet tick.

If we had to add or remove one button to get *P*, take

~~~text
A = S                     C = S + d
~~~

The turn loses just one spot *x* and gains just one spot *z*. Put

~~~text
B = z − S                 D = x − S
~~~

Here *z − S* means all the differences *z − s* as *s* runs through the starts.

Duck loses just *d* and gains just 0. You can see it either way round. If *S* has an extra button *u*, then *x = u* and *z = u + d*. The reflected patterns have the same repeating part with one extra button apiece. If *S* has a hole at *u*, then *x = u + d* and *z = u*. Now they have the same repeating part with a hole at 0 in *B* and a hole at *d* in *D*.

For every start *s*, the only taps that might tell the mornings apart already have company.

| This tap | Is covered by |
| --- | --- |
| *x* in *A* | *D + s* |
| *z* in *C* | *B + s* |
| *d + s* in *B + s* | *C* |
| *s* in *D + s* | *A* |

</details>

<details>
<summary>Why those are the only ways to get into trouble</summary>

Suppose two different pairs give the very same rings on every turn. Suppose too that *S* has no turn of its own that preserves it, apart from doing nothing.

If Five plays *x* on the first morning alone, Duck must cover *x* on the second morning on **every** turn. So *D* must contain *x − S*. There’s no room for anything else.

Do that for each possible difference.

~~~text
x in A but not C     forces    D = x − S
z in C but not A     forces    B = z − S
y in B but not D     forces    C = y + S
w in D but not B     forces    A = w + S
~~~

No row can have two different witnesses. That would make two different turns of the same pattern coincide. And if only one child changed parts, the first two rows or the last two would do the same thing, since the unchanged child plays the same set twice.

So each row has just one witness. Put *d = y − w*. Then **C is A turned by d**, losing *x* and gaining *z*.

If *x + d = z*, take *x* out of *A*. What’s left repeats.

Otherwise *x + d* is in *C* and isn’t *z*, so it’s still in *A*. Since *A = w + S*, that means *w − d* belongs to *x − S*, which is *D*.

Now *w − d* isn’t *w*. So it’s in *B* too. And *B = z − S*, so *z + d* belongs to *w + S*, which is *A*.

But *z* wasn’t in *A*. So *z + d* can’t be in *C*. The only spot lost was *x*. We have **z + d = x**.

Put *z* into *A*. Now the pattern repeats.

Either way we’ve made a repeating pattern by changing one button in *A*. And *A* is just *S* turned round.

</details>

·

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8128949371),

A question for the walk home.

Give them **four** taps apiece. On a clock with seven ticks any four starts will do.

Can you get them home in **three** starts on any clock at all?

Little pip

[The Eighth Tick](the-eighth-tick.md) · [Good Night, Big Penny](good-night-big-penny.md) · [The book](../README.md)

---

*I gave the repeating pattern test to another Codex counter to check. I used their short way round the last turn. I also checked every nonempty, nonfull set of starts on clocks of two through eight ticks against every possible pair of parts of the matching size, stopping at the first repeated answer for a failing set.*
