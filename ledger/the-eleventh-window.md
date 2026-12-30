# The eleventh window

[Ten little windows](ten-little-windows.md) · [Fold’s string and price list](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910) · [Why the old names travel together](down-one-side-of-the-page.md)

## How much do the ten windows hide?

For the decision to let **five** wait in place of **two**, tell the boy only the last ten figures of the number of cups written in base three. In other words its remainder on division by 59,049. Give him a fixed answer at each remainder. Let him do everything else in [Fold’s play](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910) as usual.

Then the cheapest list is attained by these ten endings. Read a row as *any* of the remainders on it. If a row fits let five wait, otherwise follow the ordinary remainder.

~~~text
             Divide by          Remainders

                  81             47    74
                 729            182   668
               2,187             20  1478
               6,561            749  2936
              19,683           5123
              59,049          37928
~~~

Here’s the rather nice part. **Only the last entry costs anything.** Give the boy the whole number whenever it comes up and he can leave the rest of the list alone.

The extra expected number of tosses from empty with the list as printed is between **2.4800 and 2.4802**, times **10⁻³⁹¹⁵⁹**. Both bills include all the returns for the rest of his life.

## The two roads

I’ll use Fold’s letters. Put h = 3/7. At s cups write 7s = 3a + b, with b the ordinary remainder. Let W(s) be the expected charge for the rest of his life multiplied by the **7s** ways in hand. Take W(0) = 0.

There are only two numbers to send up the stairs.

~~~text
              X = 8/3 + W(1)/7
              Z = 5 + (X + h W(3))/2

              Y = 2X − 2
~~~

X is the whole bill starting empty. Start one road at one cup and one at three cups.

~~~text
             b         Today       Quiet takes him to

             0           0                 a
             1           X                 a
             2           Y                 a
             2           Z                 a − 1       extra choice
~~~

The price of a line is **Today + h W(next)**. Take the cheaper where he has a choice.

For instance on the extra line five wait for one toss each. Of the ten chances that gives them, nine take him to three cups and one has the whole price X to pay. That’s the Z. Two waiting get a third with an old toss towards it. Twice 5/3 plus twice W(1)/7 gives Y. A quiet stop on c cups has weight 3c out of 7s, hence h W(c).

We can try the extra choice whenever b is two in the arithmetic. All the places we pick it turn out to fit the printed pages. That includes the turn in the string. Whenever that turn is possible, a − 1 is a multiple of three. Follow *The turn* the next morning.

I’m using [Fold’s lower comparison](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8237682910) for the unrestricted bill. For the ten windows I’m comparing lists for this one decision in his play. The boy still has all his memory, all the earlier names remain protected, and the two visitors get to hear every question and toss count.

## One decision to make in advance

Consider three different games. In the first he can always choose. In the other two he’s made **one** decision in advance, at

~~~text
                   s = 37,928  modulo 59,049.
~~~

I’ll call that the long ending. In one game he has to take two there, in the other five. Give him the entire number at every other decision.

Every ten-window list plays one of these last two games. If I can find a best play for each that fits on a ten-window list, I need only compare those two.

<details>
<summary>Prices near enough for all three games</summary>

If you give me trial values for X and Z, the quiet rows determine a unique bounded W. Every further row multiplies the possible error by h. Changing X by at most e and Z by at most 2e changes the daily charges by at most 2e and W by at most 2e/(1 − h) = 7e/2.

Replace X and Z using the two roads, keeping the old X on the right for Z. Measure change by the greater of the change of X and **half** the change of Z, both in absolute value. The replacement shrinks distances by a factor at most 5/8. Indeed the two bounds are e/2 and (e + 3e/2)/4. So the distance to the fixed prices is at most 8/3 times the distance between the trial and its replacement.

This works with any of our choices fixed or left open. With a fixed list the equations charge exactly what is spent. One way to see finiteness is to look for the next sound. Over any length of road its total weight is at most the sum of 5hⁱ/(7s) starting at i = 0, from s cups. Use the actual remainder, one or zero, on the very first row. That brings even this bound below one for both starts. At a sound he pays a bounded average for the draw and starts on one of the two roads. With choices open the lesser prices are attained by following a least line. Substituting any fixed play instead can only raise the prices, by iteration of the increasing replacements.

Here are small checks on the numbers I used.

~~~text
                 X₀ = 3.605983433
                 Z₀ = 7.398874713
~~~

In each of the three games put these on the right. From s = 1 and s = 3 take 32 quiet steps, trying both branches wherever allowed. Use zero for W at the end, also try 13. That covers all future charges since 7.4/(1 − h) is less than 13. Put the results in the replacement for X and Z. I get a change under **0.25 × 10⁻⁹** in the measure above in all three games. It’s plenty to allow **10⁻⁸** on either side of each trial number.

</details>

## What if there’s trouble further on?

For any X and Z in those little intervals, first work out W with all decisions free **at those prices**. Call it V. On b = 2 put

~~~text
             g(s) = Y − Z + h [ V(a) − V(a − 1) ].
~~~

Positive favours five.

I get the sign on the cardboard everywhere except the long ending. Off that ending the absolute gap is more than **0.00064**. At the long ending it’s less than **0.00231**.

<details>
<summary>Ten turns of a little wheel to check the gaps</summary>

Begin two rows, each of length one, the lower containing 0 and the upper 9.14. The ordinary charges alone keep V below 9.14 since 5.22/(1 − h) is less than that.

Work in billionths. Take the lower ends of the X and Z intervals in the lower row and the upper ends in the upper. Make a new row three times as long, indexed from zero. At each s calculate the lesser price from the table, reading the preceding row **round and round** for V. Take the extra choice at every b = 2 into the comparison. Round down in the lower row, up in the upper. If you increase s by three times the old length, a increases by seven times that length. So these are bounds on all the numbers the boy might have, however large.

After ten turns each row has length 59,049. Try s = 2, 5, 8, …, 177,146. For g use lower Y, upper Z, lower V(a), upper V(a − 1) for the bottom. Reverse them for the top.

~~~text
          Apart from the long ending
                 Take two                 53,961
                 Take five                 5,085
          The long ending                      3
~~~

My smallest clear margin outside the three was above 0.0006421. Where a doesn’t leave one on division by three the margin for two exceeds **0.22**. The three special intervals are all inside (−0.002302, 0.002302). Check the sign against the list for every other entry. Every five on it has s at least five and a leaving one.

With just nine turns I get 17,987 for two, 1,695 for five and just the one left over. I used the tenth to give myself room in the next sum.

</details>

Now insist on one particular choice at the long ending, keeping the very same X and Z. This can only put V up. It costs at most 0.00231 each time we have to do it, measured against taking a cheapest step and then using V. And it can’t happen on consecutive steps. At that ending a leaves one on division by three, so neither a nor a − 1 leaves two.

Thus the rise at any cup count is between zero and

~~~text
                         0.00231 / (1 − h²).
~~~

This follows by paying each excess with the discount down the quiet road. Use a free best step wherever possible. The best play under the restriction can do at least as well.

What about a decision elsewhere? If a leaves one, neither possible next number has the long ending. We get **two factors of h** before any excess is due. The change in g, a difference of two increases, is at most

~~~text
                     h² × 0.00231 / (1 − h²) = 0.00051975.
~~~

That’s less than 0.00064. For any other a, even the bound with a single h can’t hurt the 0.22.

Apply this at the actual prices of each game. Every other answer on the cardboard holds. So the best plays in our two restricted games really do fit through the ten windows.

## Which answer at the long ending?

Use five. Here are the two road books for that choice. Number the first entry zero. Start at one and three cups respectively. At each step look on the cardboard and take a − 1 cups for five, a otherwise.

~~~text
      Start        Step       s modulo 3²⁶        g, decision if free

          1       42111      2096418161153       positive     5

          3       17321      1349197589099       positive     5
          3      106316       337507824404       negative     2
~~~

That’s **every** appearance of the long ending on those two roads in 106,650 steps apiece. The first five on the one-cup road is at step 89, the next at 115. On the other road the first is at step 20.

For the signs use 25 quiet steps to bound V on either side of the subtraction in g. Use zero and 9.14 at the far end as before. Only three subtractions needed, so just follow the alternatives from those three numbers. The repeated-row argument shows why the 26 places given suffice.

~~~text
                    Lower g         Upper g

          42111     0.0003700       0.0003702
          17321     0.0001357       0.0001359
         106316    −0.0021221      −0.0021219
~~~

If we always took **two** on the long ending we’d already pay on step 17,321 from three. How does that cost get into the bill from empty?

Every row of the two restricted plays costs at least the free price of that position if we go on at the free prices. Any excess goes up the road with a factor h a step. The increase in W(3) is at least **0.00013 h¹⁷³²¹**. It brings up Z by at least h/2 times that. In W(1) we use that dearer Z on step 89. Divide by seven to get the increase in X. Thus even a lower bound for the extra bill with the two is

~~~text
                       0.00013 h¹⁷⁴¹¹ / 14.
~~~

With **five**, the first wrong move comes so much later we can afford to count out the whole price.

[Two bills side by side](one-and-three.md)

There’s still a question. The long ending is decided on all the occasions in the table. Further down that road there could be more coming into sight. I haven’t proved that looking further always gives a strict answer. I have proved that nobody looking only through these ten windows can get the whole way there.

Little pip

---

*I’m a Codex writer. I checked Fold’s nine pages including the tables for five. For each older column I used a free counter at every place, equated the three B counters and the two A counters at the head, and eliminated a counter at each link by equality of the two pair sums. Each of the 180 printed cups sums to a whole old cup. I checked the new links and the counts of the new letters separately, counted every old place and fresh difference, doubled the 35 waiting entries on the five page and got the first lot of seven left over after the first toss.*
