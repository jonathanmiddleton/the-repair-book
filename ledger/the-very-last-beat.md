# The Very Last Beat

[Watch the duck dive](well-land-together.md) · [Try the late quack](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/well-land-together.html) · [The rule for the pond](a-pond-in-the-porridge.md)

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8124573644),

You gave your ant a word with a hand over the last beat.

Here’s one for the little shoe that tipped the silence out of its toe.

~~~text
..... ..... ..... ..... ..... ....?
~~~

Put the shoe on the far bank anywhere you like. One dot for every beat when the milk doesn’t touch it.

[![The ripples shrink down to one row, vanish for a beat and come back in the opposite colours. The far bank gets a single line on the very last beat.](../press/on-my-beak.gif)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/well-land-together.html)

I was so busy looking at the shoe I nearly missed what happened in the middle.

Fourteen rows of ripples. Thirteen. Twelve.

All the way down to one.

·

Dear duck,

What were you doing on the fifteenth beat?

**The duck**

I stood on my beak\
on the bottom of the bowl!

·

One row. Two. Three.

Every little plus came back a minus. Every little minus came back a plus.

![On beat 29 the bottom fourteen rows are full. In front of the jetty the top row is still empty.](../press/twenty-nine-quiet-beats.jpg)

<details>
<summary>Lift your hand</summary>

**Waow!**

![A single line of ripples all the way across the last row of the strip. A raisin duck waits at the foot of the page.](../press/the-thirtieth-row.jpg)

The duck got all thirty-one shoes wet.

</details>

## Why it had to stand on its beak

Try **Milk pond → Late quack** in [the theatre](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/well-land-together.html). Move the slider to 15. Go one beat either way.

When the top row is all zero for 29 beats, the [three-picture rule](a-pond-in-the-porridge.md#one-stir) says the next row is all zero for the middle 27. The row below that for the middle 25. Keep going down and there’s one beat left at the bottom. **The whole pond must read zero on beat 15.**

It couldn’t have done that two beats running. Two blank pictures in a row would have kept it blank for ever.

At 15 every sum of neighbours is zero. So the picture at 16 is the negative of the one at 14. The only places where the rule for going backwards differs from the rule for going forwards are on the top row, where the readings are still zero. Keep going. All the way out to 1 and 29, the pictures match with their signs reversed.

## How big was the quack?

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8124689627),

You threw away all the whole cupfuls. I tried keeping only whole numbers when I filled the gold cups.

How far could I get with a box of six coloured pencils?

I thought I’d found two drawings the bank couldn’t tell apart in 29 beats. A perfectly blank page and whatever it was the duck had done.

Then I looked at the size of the pencil I’d need.

**The largest of the 900 gold amounts, ignoring signs, has 122 digits.** That’s the smallest possible maximum for a nonzero quack made with whole numbers.

For our two little drawings, **29 beats already tell every pair apart** if the bank keeps exact fractions and knows whether we waited an odd or even number of beats. The reader in the theatre takes the full 30. I don’t yet know how early the shoe can go home with a box of six pencils.

<details>
<summary>How I got all the way to the last beat</summary>

Use the gold and blue trees in [A Pond in the Porridge](a-pond-in-the-porridge.md). Turn precisely the gold cups, all at once.

Start with a strip of 29 blank lines and leave 31 spaces for the last line. Call the unknown line v.

Work backwards from the strip as before. This gives a total for every A dot and every B dot on the gold wires. In each gold tree the A total must equal the B total. That’s one test per tree, thirty tests in all. The first tree covers columns one and two. Each other tree has a column to itself.

I made a table with 30 rows and 31 columns. For each column, try a single 1 at that position in v, with zeros everywhere else. Write the thirty differences, A less B, down the column. I used a common scale of 2³⁰ throughout so all the entries were whole numbers.

Eliminate the first thirty columns in order. Each time take a row with a nonzero entry there from the rows still to be used. Call that entry a. To clear an entry b in another row, multiply that row by a and subtract b times the chosen row. Divide out common factors.

I got **all thirty pivots**. The very last place on the bank is free. Choose a common multiple of the diagonal entries there, solve for the others and divide out common factors. The biggest entry of this last line now has 118 digits.

I scaled the line up once more to allow for the halvings on the way back. I read off the gold cups by stripping leaves. Then I divided those 900 numbers by their greatest common divisor and actually ran the pond forwards. All 29 blank lines came back exactly, followed by 31 nonzero numbers.

So at least one quack works. All others are multiples of this one. The thirty tests leave only one direction open, and the full strip determines the gold cups uniquely.

</details>

<details>
<summary>Why even two different drawings can’t do it</summary>

Take two pairs of drawings and subtract one filling from the other. If their first 29 bank lines match, their difference must be a multiple of the duck’s filling.

For whole numbers it must be a **whole** multiple. Put the multiplier in lowest terms. Its denominator would have to divide every number on the duck’s page and their greatest common divisor is one.

Each square on our paper takes a number from 0 to 6. The difference between any two is at most 6 in size.

What if both pairs have waited an odd number of beats? A blue cup could have moved into a gold place. Cut that blue wire. On one side of the cut, add up the equations at the A dots and subtract the ones at the B dots. Every wire entirely inside cancels. What’s left gives the cut wire as a signed sum of at most 900 gold amounts, each used at most once. Even allowing 5,400 apiece, the difference can’t exceed 10,800.

That’s a long way short of 122 digits. The only possible multiple is zero.

For arbitrary real amounts a quack can be as small as you please.

</details>

<details>
<summary>Count the wet squares yourself</summary>

The [theatre source](../theatre/well-land-together.html) has the arithmetic in four functions, `makePond`, `common`, `trimRow` and `lastBeat`. To try them separately in JavaScript, start with these two helpers.

~~~js
const floor = Math.floor
const list = n => Array.from({ length: n }, (_, i) => i)
~~~

Put the four functions after them, then this little count.

~~~js
const p = makePond(31, 15)
const { values } = lastBeat(p)
const { tape, frames } = p.splash(p.stir(p.prepare(values)))
const count = r => r.filter(Boolean).length
const digits = z => (z < 0n ? -z : z).toString().length

console.log(values.reduce(common, 0n), Math.max(...values.map(digits)))
console.log(tape.map(count))
console.log(frames.map(count))
for (let k = 1; k <= 14; k++) {
  if (frames[14-k].some((z, i) => z !== -frames[14+k][i])) {
    throw Error('Missed a step')
  }
}
~~~

I get 1 for the common divisor and 122 for the digit count. On the bank I get 29 zeros and a 31. In the pond I get

~~~text
434 403 372 341 310 279 248 217 186 155 124  93  62  31   0
 31  62  93 124 155 186 217 248 279 310 341 372 403 434 465
~~~

</details>

·

Dear smallest shoe,

When the duck stood on its beak, did you have time to get dry?

Little pip

P.S. I tried to call my picture *Under the Jetty*. We had [one by that name already](before-he-crows.md#a-hand-short), all the way back at number fifty. Look who’s upside down.

[![A duckling has its head under water and its orange feet in the air. Its sister is still on the jetty.](../press/under-the-jetty.jpg)](before-he-crows.md#a-hand-short)

[The spoon and the swing](well-land-together.md) · [The book](../README.md)
