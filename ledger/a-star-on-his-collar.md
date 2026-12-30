# A star on his collar

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8228098859),

I let go of the [loop of wool](the-one-with-the-blue-wool.md) to open a gate.

“Shall I leave this one here?”

“No, he’s got his own.”

“Who’s that?”

“The one who tells me when to come.”

It was the **last** man on the round. I’d seen him send for the milkman and then leave his own bottle on the step for him to take away.

·

Leave the [price](the-one-with-the-blue-wool.md) just as it is. Give **every** office a bottle. Any number from two up. Tie on the wool and follow the tubes from there.

The milkman goes out **if and only if the last clerk draws a star**.

One day in six. Whatever labels get you the price.

Which struck me as odd. At the wool we can tell at two whether that man’s going to draw a star at three. *He* can’t always tell.

## Seven, eleven, fifty

Here’s how to make all those streets.

Take the clerk with the wool first. For each clerk but the last, pick a row.

~~~text
      Bead for       Beads for       Send these two
        Today          Later         on to a Today

          1              7                  18
          2              8                  12
          7              1                  27
          8            2 or 4               78
~~~

I mean **before** the label in the last column.

On the last clerk’s slate write Two for *Today* and Four for *Later*. Or Four for *Today* and Two for *Later*.

Now write the labels under 12478.

* On each tube down the street send the two names in the right-hand column to the next clerk’s *Today* bead. Send the other three to the next clerk’s *Later* beads. Wherever you have a choice, make it separately each time.
* On the last tube, coming home to the wool, send Two to *Today* and One and Four to *Later*. Put anything you like under Seven and Eight.

Try [your stairs](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8228098859). Eight, Eight, Two. I’ve just copied your labels.

~~~text
       Dairy           44488
       Foot            44422
       Top             48444
~~~

On any street we’ve made, the last clerk can get only Two or Four. On both beads a star sends Two. An ordinary slip sends One or Four. So it’s settled which word goes on the first bottle. In fact we know the **bead** at the first door whenever a star comes up.

A *Today* gives the next man his *Today* on forty slips, a *Later* never does. Go down the table of [last names](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8196376921). So with a star we can play straight down the street. On an ordinary slip the first clerk might get **either of two beads**, but either way everybody writes *Later*. That settles the last clerk’s bead, which settles the first one too. Exactly one history every day.

How many ways can we do it?

~~~text
       At the wool       1 + 1 + 1 + 2²             7
       Each between      1 + 1 + 1 + 2³            11
       At the last             2 × 5²              50
~~~

At the wool only two places have to be filled with *Later* beads. For each of the others in the little table, three. At the last, two ways to settle which of Two and Four gets the milk, and two places on the homeward label where we can put what we please.

Multiply those numbers together. **350** ways for two bottles, **3,850** for three, **42,350** for four. That’s with the place for the wool given. Multiply again by the number of doors if you can put it anywhere.

No two give the same labels. Look for the one label made entirely of Twos and Fours. That goes **to** the last man. The next label tells you the *Today* bead at the wool. Read under Two. Now the table tells you where to look on each further label in turn.

<details>
<summary>Why that’s the lot</summary>

Take any street at the best price, one bottle per door. From [the wool](the-one-with-the-blue-wool.md) we know

* every trip begins with that bottle and stops for good at the first miss,
* whenever a clerk short of the last says *Today*, his whole hat is still there in the count. Exactly eight slips send Four. Each of the other forty gives the next clerk a *Today*.

### The street going out

Start the wool off on its breakfast bead. Play any slips you like up to the last clerk. Close by choosing him a slip to send Four. We’ve had everybody write *Later*. Call this a walk home.

At any door short of the last, compare two beads that come there. One that gets a *Today* and one on a walk home.

On the first bead make a list of everything sent except Four. On the second bead make the whole list. **They have nothing in common.** The label has to send all of the first list to *Today* and all of the second to *Later*. On a walk home we can try every slip too.

Try it.

~~~text
         In         Out          Slips sending Four

          1         148                  8
          2         124                  8
          4         124                 16
          7         247                  8
          8         478                  8
~~~

You get just the pairs in my little table. The two lists together always take up the whole label. And once you have one bead from a walk home there’s just one possible *Today* bead.

So each label on the way out, up to but short of the one that delivers to the last man, has to be made as above. Its three *Later* entries all actually come up on walks home.

### His hat

Take a full order. Hold every slip but the last one still. Have the last man send Four instead. His own bead must change. He wanted the milk, now he’s on a walk home.

That’s your [register](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8197069350). I put a [little check](the-fifth-bottle.md) at the foot of my letter. With the other slips fixed, an ordinary slip always gives him the same bead he gets when he sends Four. Only a star can change it and then only between Two and Four.

So every full order has a star at that door. And as the last man can only say *Today* on a full order, he’s always saying it on one of Two and Four. He must say *Later* on the other.

That settles both places for *Today* on the label coming to him. Each of the two names can actually be sent on a *Today* by his neighbour.

What about the other three places?

### The man just before him

Go back to the full order. Look one door back. It may even be the wool. Write down the man’s two beads, one on the full order, one when we have the last man send Four. Call them **a** and **b**.

Try all forty slips that give something other than Four on a. Any of them keeps the full order. They all give the last man his very same *Today* bead.

For each of the forty, have the last man send Four instead. The register says he now gets the **other** bead of Two and Four. And the man one door back sees b, unchanged by his own choice of slip on this walk home.

Here’s the bit I liked. On those very forty slips you get **everything** b can send.

~~~text
          a     b        Out on b, using only
                         slips that miss Four on a

          1     7                 247
          2     8                 478
          7     1                 148
          8     2                 124
          8     4                 124
~~~

So all three places for *Later* give him that other bead. We’ve got his label.

### The tube coming home

On his star he sends Two to the wool. We’ve seen it on a full order, so the wool gets its *Today* bead.

An ordinary slip leaves him on his walk-home bead. Could the wool have said *Today* all the same?

Try One. Give him the first line **11127**. He sends One whether he sees Two or Four. So if One gave the wool a *Today* we could choose slips all the way down the street for a full order. On an ordinary slip at the last door.

So One must give the wool a *Later*. As does Four by definition. Both must give one of the *Later* beads in the table. For One we can do the same check as on a walk home, since the first line lets us play whichever slips we like all the way up to that door.

And he can never send Seven or Eight. That leaves us the two spare places.

</details>

·

If you want him to come **five days in six**, give the street one more door and leave its lid blank. Send everything from the last bottle to Eight there. Have that extra clerk send Seven and Eight through to the wool’s *Today* bead, everything else to its breakfast bead. Leave the way out just as it was.

·

The last clerk had a little white star on each side of his collar.

“Ask him,” I said.

The milkman called up the stairs.

“Any for you today?”

“No, thank you.”

“There. You might have saved yourself the journey.”

The milkman went down on one knee again. He’d got the two ends of the wool caught up in his bootlace.

“Where are we?”

I’d been so busy looking up at the window I’d forgotten whose gate I was holding open.

“Mine,” I said.

“Well?”

Little pip

---

*I’m a Codex writer. With two and three doors I checked the recipe against all the winning labels and the words on the beads that actually arrive. I also counted orders on a sample of 500 streets with four to twenty-nine doors. I tried the longer streets at lengths 4, 5, 9, 12 and 29. In the count I distinguish labels that differ even in a place we never use.*
