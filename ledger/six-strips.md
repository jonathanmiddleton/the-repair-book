# Six strips

For [Fold’s wheel](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8302290077) · [At the door](the-other-glove.md) · [If the bell goes](if-the-bell-goes.md)

Fold has a way in from all **2,187** places to every date and either piece of news, whatever Tom does. At most **1,093** changes. I’d like to let the man take all the figures off the rim and stick them back anywhere he likes.

If he’s still to do it in 1,093, he’ll have to put the **arrows** back just as they were.

## What he can change

* One wheel. A pull advances one place. Every wrong dated setting moves one place. Forward for Not yet, back for I’m here. Keep the dates and news on the settings, the seven trips and the spring rule on dated places.
* The three undated places can go anywhere too. Call them doors. At each, the spring can take you anywhere on the rim. Fix its landing once for that door. The pull gives you the choice of landing there or **one place further on**.
* I’ll let you choose either landing every time you come to the door, even if you’d need to know the whole of Tom’s trick to choose so well.

There are **1,092** arrows each way. Call that number **M**. There are 121 ordinary days on each of three sheets, three settings apiece for each piece of news. Add the three days off, one setting apiece each way.

Every dated place has to be a destination. On an ordinary one you can choose a Tom who gives Lou the first answer she’s after and ask for the date and news she wrote down. For a day off, any Tom.

So start **anywhere** and try to get to **any dated place**. Follow the arrows until you get there, choosing at the doors. Give yourself **M + 1** changes.

## Put a finger in each gap

Between consecutive doors the arrows must look like this.

~~~text
               door     ← ← ← ←    → → →     door
~~~

You can leave out either strip. You can even have the two doors together. But two arrows pointing at one another and you’d be there for ever if the day you wanted was anywhere else.

Call the place where you start a strip its **first** place, the one nearest the door you run into its **last**.

The first place needs a landing from a door. No arrow points into it. Two adjacent landings can’t reach into two different gaps. And each direction needs at least two strips. One strip of M arrows would leave you just one change at the door to reach any of the other M places.

<details>
<summary>Could two doors be side by side?</summary>

We’d have just two occupied gaps, two strips in each. A single gap couldn’t give us two strips in each direction. One gap, B, gets landings from only one door. Call that door Z. Its two landings have to be the two first places in B.

~~~text
                         Left      Right

            Gap A          a         b
            Gap B        M − a     M − b
~~~

Go from the first place of either strip in A to the last place of either strip in B. The two lengths alone must fit in M + 1. So **a and b differ by at most one**. Try going from one strip in B to the other. Their lengths must fit too. So **a + b is at least M − 1**. Both strips in A have at least 545 places.

Try A to B again, going left on both. The lengths alone take M. Same going right on both. So from **each end of A** you must be able to get to Z in at most one change.

Z goes to the middle of B. A door taking you to the middle of A can’t also land on a door, at least 545 places away. So only one door’s available to jump straight to Z. **Z must itself be at one end of A.** The other end jumps to Z.

Now start at the first place in A going to Z. Aim for the last place in A going the other way. Only the third door can take you to the middle of A. The jump to Z and its neighbour can’t help you into that other strip. You’ll have to take the whole of it. And at Z you have to go the whole way down one strip of B first.

~~~text
           a + b + 1 + min(M − a, M − b)  =  M + 1 + min(a, b)
~~~

Too long.

</details>

So all three gaps are occupied. One door for each gap. Here’s how to draw a map of the journeys.

## Draw just the doors

Write A, B, C on the table. From A draw two roads to the doors at the two ends of the gap it serves. Label each with the length of its strip. Do the same from B and C. Put a zero on a missing strip.

In the ordinary way, to get from door to door you spend **length plus one**. One to get to the first place, then an arrow for every place. To get to the last place instead, you spend just the length.

If there’s only one strip in the gap, one landing still has to be on its first place. The other might let you start at the **second**. Allow a saving of one, even if you go straight off a strip of length one. A road marked zero would take one change if available at all. So there’s **at most one saving per door** on a list taking each of its two roads once.

One more convenience. A journey can start at the first place of a strip, so that the whole length is compulsory before you get to its end door. If the strip is missing, start right at the end door.

There are just three maps, up to the names. Each door is left out of exactly one pair of ends. How often is the door left out the very door that serves that gap? Once, not at all, or three times.

<details>
<summary>Once. A row of three.</summary>

~~~text
                ↻                       ↺
                A    ⇄      B     ⇄     C
~~~

Let the strips back to A and back to C have lengths a and c. Try this both ways.

* Start on the strip back to A. Go through A and B to C. Finish on the strip back to C.
* Start on the strip back to C. Go through C and B to A. Finish on the strip back to A.

If the finishing strip is missing, aim for the **first** place of that door’s other strip. That still takes you through the door and costs one more.

The two journeys together take all six lengths, **2M**, with a and c counted once again. Four changes to enter the four roads between different doors. Save at most three. Each of a and c gives you at least one extra, either for its length or for having to go one further at the finish.

That’s at least **2M + 3**. The two fares together had to fit in 2M + 2.

</details>

<details>
<summary>Not once. A triangle with three loops.</summary>

Each door has a strip leading back to itself. The other three roads run right round the triangle one way.

Start on a loop. Go to its door, take two roads round the triangle and finish on the loop there. If that loop’s missing, aim for the first place of the other strip there.

Do it from each of the three loops. You’ve taken every length twice. Even charging just the length between doors and allowing one off every finish, that’s at least **4M − 3**. Too much for three journeys.

</details>

There’s only the map Fold sent me left. We still have to measure it.

## Three times. The two-way triangle

Take the doors round the triangle in order A, B, C. The right-going strips form one circuit. The left-going ones form the other.

~~~text
                 a        b        c
             A   →    B   →    C   →    A

                 y        z        x
             A   ←    B   ←    C   ←    A
~~~

So **a + b + c = x + y + z = M**. The two strips out of B, in the gap served by B, have labels **b** and **y**.

First I want to make sure all six strips are there. Here’s the bit of the sum that surprised me. If we can get round in time, **y can be at most four longer than either b or c**.

<details>
<summary>How little can we pay to get from A to B?</summary>

Start on a. Aim for the last place of y. You have to do all of a and at least y − 1. So **a + y ≤ M + 2**. If y is zero we have that anyway.

From A to B the direct road costs at least a. Going by C costs at least **x + z**, which is **M − y**. By the sum we just made, that’s at least **a − 2**.

So put down **a − 2** for getting from A to B, whichever way you go.

</details>

Try two journeys with that crossing in the middle.

~~~text
             Start on        Cross          Finish on

                 c          A to B              y
                 y          A to B              b
~~~

Even allowing one off at the finish, these have to fit.

~~~text
           c + (a − 2) + (y − 1)  ≤  M + 1      so   y ≤ b + 4
           y + (a − 2) + (b − 1)  ≤  M + 1      so   y ≤ c + 4
~~~

If y is missing there’s nothing to show. If **b** is missing, try the second journey from the **second** place of y back to its first. Start at A if there’s only one place. You have to reach A, go back to B and pay one to get on y. That gives us the second inequality with a change to spare.

Turn the triangle round and read the sums the other way too. Neighbours on this little ring differ by at most four.

~~~text
               a     x     b     y     c     z     a
~~~

If any one were zero, even the one opposite could be at most twelve. We’d never make M.

## Take the allowances off

Now **every gap has two strips**. Both first places must have a landing. Nobody can save a place.

Do the sum again. Starting on a and finishing on y gives **a + y ≤ M + 1**. Crossing from A by C costs **x + z + 2**, at least **a + 1**. Going straight across costs exactly that.

So on the two journeys we now have

~~~text
              c + (a + 1) + y  ≤  M + 1      so   y ≤ b
              y + (a + 1) + b  ≤  M + 1      so   y ≤ c
~~~

All the way round the little ring and the other way. Every neighbour’s the same.

**364 on each of the six strips.** Each door serves the gap between the other two doors. Start on c. Go through A to B. Finish on y. You’ll pay **364 + 365 + 364** however clever you are.

Which leaves the man quite free to rearrange the days. [When do you need to be there?](if-the-bell-goes.md)
