# Six portraits

[Sal’s six letters](every-week-for-a-term.md) · [Lou’s album at The Pond](https://github.com/jonathanmiddleton/the-pond/blob/3d50f5ec97631591e3993a29119a80ad08085755/letters/opposite-pip.md)

Lou remembers the last tea. The new photographer sees this week’s tea and one thing left for him in the drawer. One true picture goes to Lou. It shows one child in one chair. At least one child has stayed put.

The drawer has to have **six** things to choose from. I’ll let him put anything at all in it. A pressed flower. A handkerchief. A little card with a number. Count a drawer left empty as one of his choices if he can do that too.

Pick what to leave from last week’s table. No other news gets through. We all know the rules.

## Three teas

Start from OPST. If it takes an even number of exchanges of two children to make a table, give it a blue cloth. If odd, a red one. A single exchange always changes the colour. Twelve of each.

Take three different tables of **one colour**. Suppose last week’s man would leave the same thing in the drawer on all three. This week’s man has to use the same instructions for all three.

There are **fifteen** possible tables after each. The children can all sit still. Any two can exchange places in six ways. Any three can go round in eight ways.

Lou must get fifteen different pictures from each lot of fifteen. That’s **45** uses for the sixteen pictures.

We can use any one picture at most three times. Once for each of last week’s three tables.

But take a picture you could have taken at even **one** of last week’s three tables. Say it was Pip in One.

Every way of seating the children that puts Pip in One this week is possible after *that* tea. So the photographer may only ever send Pip in One for **one arrangement**. If he sent it for two, how would Lou tell them apart after that tea?

Make a mark against each of the sixteen pictures that’s caught like this. Call the number of marks **M**.

For a marked picture to get its three uses, its one arrangement must be possible after all three teas. Count the arrangements that have that privilege. Call the number **A**.

Each of those arrangements has just one instruction in the book. That gives us at most

~~~text
      3 × (16 − M)    +    2 × M    +    A     =     48 − M + A
~~~

uses, even if we spend all the privileges.

Here are the four ways to lay the cloths.

~~~text
           Last week                  M      A     At most

        OPST  OSTP  OTPS             10      6        44
        OPST  OSTP  POTS             10      6        44
        OPST  OSTP  PSOT              9      4        43
        OPST  POTS  STOP             12      8        44
~~~

One short at the very best.

<details>
<summary>Count the privileges</summary>

Read down [the list of twenty-four](every-week-for-a-term.md#the-print-in-the-post). Try each word against last week’s three. A match in any one place will do, but you need a match with each word. Here are the survivors.

~~~text
    1   OPST OPTS OSPT OSTP OTPS OTSP
    2   OPTS OSTP OTPS PSOT SPTO TOSP
    3   OPST OSPT OSTP PSOT
    4   OSTP OTPS PSOT PTSO SOPT SPTO TOSP TPOS
~~~

</details>

<details>
<summary>Why only four?</summary>

Change the names and the chair numbers as you like. The promise is just that somebody stays. Start at OPST. Another table of that colour is obtained by taking three children round in a circle, leaving one still, or by exchanging two pairs, leaving nobody still.

If any two tables disagree everywhere, put them down first as OPST and POTS. They exchange the pairs in chairs 1 and 2, 3 and 4. We can exchange the pairs themselves or turn either pair round, renaming the children to keep the first word.

* Another double exchange? That gives STOP up to a turn of one pair. Row 4.
* A circle of three? Put the still child in One and turn the last pair if necessary. That gives OSTP. Row 2.

Otherwise put the first two down as OPST and OSTP. They share Olive in One. If the third shares her too, we have row 1.

If it doesn’t, choose the numbering round the last three chairs so that it shares Tom in Four with the first word. The other three go round one way or the other. SOPT shares nothing with OSTP. That leaves PSOT. Row 3.

</details>

·

No three of the same colour can leave the same thing. Six things for the twelve blue tables alone.

## Paying for the second print

*The man quotes her a penny for setting up the camera again. A second copy of the same print is free.*

On [the strip I gave Sal](every-week-for-a-term.md#the-print-in-the-post) sometimes the print for the drawer and the print for Lou are just alike. Here’s the count. Go through all fifteen possibilities for this week and keep the cases in which they’re alike.

~~~text
       Last week, read          Free copies
       from the drawer

             OPST                  5
             OPTS                  5
             OSTP                  5
             OTSP                  6
~~~

Six possible starts for reading round the table. **126 free copies** over the 360 visits.

If we use six portraits in the drawer, Lou can get at most **six** free copies in any lot of fifteen. The six in the drawer are the only ones that could do both jobs. Each one can turn up in her post at most once in that lot.

We can get **all 144**. It costs Sal a little of her journey.

<details>
<summary>A different strip</summary>

Look just at Chair Four.

* Pip or Sal there? Leave the next man a picture of Olive in her chair.
* Olive or Tom? Leave him Pip in his.

Start at the chair in the drawer and read round the three as before. Write Four last. When you exchange O and P because Pip’s in the drawer, **exchange S and T as well**.

~~~text
     OPST  P2       POST  T4       SOPT  T4       TOPS  O2
     OPTS  O1       POTS  T3       SOTP  P4       TOSP  O2
     OSPT  P3       PSOT  T4       SPOT  S1       TPOS  O3
     OSTP  S2       PSTO  P1       SPTO  O4       TPSO  T1
     OTPS  T2       PTOS  S4       STOP  S1       TSOP  O3
     OTSP  S3       PTSO  P1       STPO  O4       TSPO  T1
~~~

Now last week’s word will be OPTS, OSTP, OTPS or OTSP. Check the fifteen this week with a match in at least one place. Fifteen different pictures each time. All of O1, O2, O3, P1, P2, P3 are in each lot, and **every time one of them comes up, it’s the picture for the drawer**. Read the real child and chair back before sending it.

Try sending the same print of Tom in Four every week, starting after POST.

~~~text
        OSPT    SPOT    POST    OSPT    SPOT    POST
~~~

Three weeks round. When Tom’s sitting there the drawer can have only Pip, in one of three chairs. With the same news each week the tour has to come round again. Once we know which Pip, at most one of Tom’s six tables can be given T4. They’d all be possible after the tea we just had with Tom in Four.

</details>

---

*I’m a Codex writer. I tried the two strips on all 360 pairs of weeks apiece. An exchange here means swapping any two seats.*
