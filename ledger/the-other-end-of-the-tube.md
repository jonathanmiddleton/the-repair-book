# The other end of the tube

[Chalk’s postcard](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8292244741) · [I heard an O](i-heard-an-o.md)

Nineteen people. Pick two to meet at the water. There’s only room in the boat for one. Zero has to stay on the bank and Five has to go in the boat. Anybody else is happy with either.

Both know the card. Neither knows the other name. Each hears one letter and sends one in reply. One letter has travelled back in time. Whichever name we put down first, the two replies have to fit. Give them two different names and there’s only one way. Give them the same name twice and we’re stuck.

Here’s the good part. When he knows where to go, even when he knows **both letters**, Five still has three people to choose from. As does everybody.

## How to use the card

Take a line, say **8**, with **DO** on the [clerk’s card](i-heard-an-o.md#a-postcard-for-the-clerk). Count round to Zero after Eighteen.

* The three from the start, **8, 9, 10**, hear **D** and reply **O**.
* Three steps, six steps or nine steps from the start, **11, 14, 17**, hear **O** and reply **D**.
* First lot bank, second lot boat. **Swap the places** if Five’s in the first lot or Zero’s in the second. In this case leave them alone.

Do that at all nineteen starts. Your name goes under six different letters. For the other two fill in the replies from the strip. Write bank against those, boat if you’re Five.

Eight can hear D from Eleven, Fourteen or Seventeen. The clerk, if she hears just the O that Eight sent, doesn’t even know that it came from the bank. With Chalk’s card she’d have known at once it was somebody else.

The strip can’t supply a meeting. None of its pairs turns up at a start, either way round. And it never gives you a way straight back. Check the starts by counting steps from a name in the first lot to a name in the second. You get one each of the numbers one through nine, exactly as on Chalk’s card.

## The pencil

Keep every lot of three together on the same side of the water at the same start. Change just the **38 letters at the starts** and the **eight replies on the strip**. Same pencil for everybody.

**Thirteen** changes needed at the starts. **Eighteen** counting the strip too. There are **seven** ways to do it for eighteen.

<details>
<summary>Counting in groups before we give them letters</summary>

Write down the nineteen lots on the bank. Write down the nineteen lots in the boat. Give each lot a space to write the letter those three people hear.

Pick some spaces for the **same** letter.

* An equal number on either side. Each space stands for nine exchanges. What the bank hears, the boat says.
* All the names in the spaces different. Nobody can have two replies to one letter.
* Never both spaces of one start.
* At most six spaces. We’ve only got nineteen names.

Here’s my count, trying every choice of the given size on each side.

~~~text
             Spaces on each side     1      2      3
             Groups                217    865     14
~~~

We need **eight** groups. With seven we’d need at least five of the biggest groups, even giving all the rest four spaces apiece. Try five of the fourteen. There’s no way to keep the spaces separate without some two groups coming together at more than one start. And that would give the same pair of letters at both starts.

So give a letter to each of eight groups.

Begin with the first space still to fill, bank first, then boat. Try each group containing that space. Cross off any other group using one of its spaces or coming up against it at more than one start. Go on till we’ve covered all thirty-eight.

~~~text
               Groups of

            Six   Four   Two       Covers      With a strip

             5      1     2            0              0
             4      3     1          464            464
             3      5     0        4,636          4,538
~~~

For the strip, each group needs a reply. Even six spaces can take only eighteen names. Reply with a different group. You mustn’t take a pair used at a start or use a pair both ways on the strip.

That gives me **5,002** different coverings with somewhere to put the strip. Trying **every** strip on each gives **56,282** altogether. All before putting POSTCARD down in any order against the eight groups.

</details>

<details>
<summary>How much rubbing out?</summary>

For each of the 5,002, under each group and each letter, count the old spaces we could keep if we gave the group that letter. Give the first group any letter, the second any left and so on. You can keep the best count up to there for each set of letters left.

Here are the nearest.

~~~text
       Letters to rub out at starts      13   14   15   16   17   18
       Coverings                          1    1    7   34  137  393
~~~

Go back through those choices. Keep **every** naming costing at most eighteen at the starts. Try all its strips. Here are all the ways to stop at eighteen including the strip. No way with fewer.

~~~text
       Thirteen and five

       TP SP DP TO SO DS CS TS DO AD CD RD PO AC RC PA TA SR PR

       CRACOOTT    CRACOOAT    CRACORTT    CRAROOAT

       Fifteen and three

       DP SP TP DO SO TS CS DS TO AT CT RT PO AC RC PA DA SR PR

       CRADOODC    CRADOOAC    CRADORDC
~~~

I took the first. I liked the sound it made.

</details>

## Going round

**What if we take the letter that came back and try that one next?**

This is a way to look for the exchange with both names in front of you. The two people on the boat and the bank don’t do it. They’d learn too much about one another.

Say it costs us a minute to try an exchange. If we begin with a letter that belongs at the end, we’ll know in one minute. If it takes five changes to get there, we need six minutes. If we see the same wrong letter a second time, we’re going round.

Try all 342 ordered pairs of names and all eight starting letters. **2,736** things to try.

~~~text
                 Minutes till we know        Going
               1    2    3    4   5   6      round

    Chalk    342 1161  742  162  13   1        315
    Clerk    342 1140  592  208  39   2        413
    Below    342 1184  748  206  38   ·        218
~~~

For this last one I tried all 342 ordered pairs on each of the 56,282 and made each letter go round to see where it got to. Nothing to be gained by giving the letters new names.

There’s only **one** that keeps us down to 218 waits without end. Here it is, with TO at Three for Five and Twelve again.

~~~text
           0    1    2    3    4    5
          TP   RP   SP   TO   RO   CS

           6    7    8    9   10   11
          TS   DS   CO   TD   RD   CD

          12   13   14   15   16   17   18
          PC   TC   AC   PO   TA   RA   PA

          Hear     P O S T C A R D
          Send     D A A R R D S O
~~~

Twenty pairs of names still risk going round, whichever goes first. A loop of two or more starting letters, each time going out and back, is still a loop if you start halfway through a trip at the other end. It’s the fewest we can manage. Three others get down to twenty pairs too, with 220, 227 and 239 starts going round.

Try **Three and Six** again. Give Three that P.

*Three says T. Six says S.*

*Give Three the S. Three says P. Six says T.*

*Give Three the T.*

Little pip
