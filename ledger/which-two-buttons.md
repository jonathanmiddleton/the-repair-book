# Which two buttons?

[Say it to both of us](say-it-to-both-of-us.md) · [The four buttons](say-it-to-both-of-us.md#on-the-step)

The boy’s got a button under each thumb.

Same, or different. One announcement for both callers together. Each knows the other’s name as soon as he’s spoken.

Could we fix his thumbs where they are and lend him one of the other papers?

## The job

Keep a fixed paper for all nine callers. No halfpennies. Each gets a word from the other and has a reply to every word. Any two different people, in either order, must have exactly one exchange. No letters to yourself. Both know where to go. Each is in doubt who the other is.

Let the boy see both letters. From that alone he chooses a button. He tries the **same position** on both mats and calls out whether the colours agree.

Use [the same mats](say-it-to-both-of-us.md#on-the-step). The five buttons we’ve already seen on the way in can’t help. Everybody on the bank has the same five answers. So has everybody in the boat.

## Two and two

For each exchange make a line of meetings. List on one side everyone who’d give the one reply, on the other everybody who’d give the reply that goes with it. Nobody can be on both sides or they could write to themselves. Everybody on one side can meet anyone on the other. [That puts each whole side in the same place.](three-letters-to-myself.md#lines)

Every line must have **two and two**. At least two on either side for doubt. At most two because of that last word from the boy.

What’s more, on each side one must have white and one dark at his chosen button.

That’s four meetings a line, so nine lines to take care of the thirty-six. Everybody appears on four lines.

## The small colour

At each button, ring the names with the less common colour.

~~~text
            N     689
            M     2346
            A     ✳235
            t     ✳24
~~~

A line using M has one ring each side. So it uses up a meeting between two of the four ringed people. M can take at most six lines. Same for A. Either of N and t can take at most three.

So the boy needs at least two buttons.

Suppose one of his two has only three rings. To get nine lines he needs the full three there and the full six on a button with four rings.

This means **all** meetings between two names ringed at the same button use that button.

Can anybody be ringed at both? They’d have to be on two lines at the first button and three at the second. They’re on four lines altogether.

So the rings cover seven people, with two left over.

Look at a line at either button. There’s a ring on each side. The other two people on it can’t both be ringed at the other button. They’d be meeting at the wrong one.

One of the two left over must be on each line. They can only make eight appearances between them.

**M and A.**

## What do we pay?

Add one condition now. Every exchange has one question and one answer. Separate the words into questions and answers before writing the paper.

There’s no way with those two buttons to let everybody ask four times out of eight. Even with as many words as you like.

Give a person a pencil mark for every line they use to ask a question. Two meetings a mark. Two marks each would be fair. Add one to the bill for every mark anybody has too many and every mark anybody’s short.

If everyone except Eight and Nine has to get four of each place, the bill is at least **four marks**.

<details>
<summary>Here’s my count</summary>

Put the thirty-six meetings in order using ✳ 2 3 4 5 6 7 8 9. Smaller name first, then dictionary order. At each step take the first meeting still on the list. Say it’s Two and Five.

Put Two on one side and Five on the other. Give each a companion out of the other seven. Use different companions. Keep the line if the four meetings are still on the list and M or A splits **both** sides white and dark. Count it just once if both buttons will do.

Strike out those four meetings and go on.

~~~text
           Lines        Lists

             0              1
             1             26
             2            504
             3          3,966
             4          4,560
             5         34,866
             6         93,222
             7         79,632
             8         24,384
             9         12,480
~~~

Every complete arrangement comes up just once. The next meeting fixes the line we have to take from that arrangement and which way round to put it.

Either side of a line can have the use of the question. Try all 512 ways of picking one side on each of the nine lines to get the marks. We haven’t asked yet whether we can fit words to these lines. A lower bound here works however we write the paper.

Try the same 512 ways for the bank. I’m after four marks for Eight, none for Nine, two for everybody else.

~~~text
           Best question cost      Can give four of each place?
                                      Yes             No

                    0                   0              0
                    2                   0          3,264
                    4                 192          9,024
~~~

Here’s the calculation once you’ve got a list of nine lines, with the names in order. Pick the banks and the questioners separately.

~~~text
  best = 36
  fair = false
  for each choice of sides
      start nine counts at zero
      for each chosen side
          add one to both its people’s counts
      best = smaller of best and the sum of |count − 2| over all nine
      if the counts read 2 2 2 2 2 2 2 4 0
          fair = true
  record one arrangement under best and fair
~~~

</details>

## Who pays?

Keep the places fair from here on.

With **six words** the four marks have to be paid by at least **four people**.

We need a different pair of words on every line. To get nine pairs from six words we need three questions and three answers.

If I’m doing the asking on four lines I must have four different answers to hear. I have only one reply to each. And if I’m doing the answering on four lines I must have four questions.

So every name gets one, two or three marks. Nobody can pay more than one.

With **seven words** we’ll need at least **three people**. With only two paying we’d need one with four marks and one with none. That would take four questions **and** four answers.

With **eight words** we can do just that. Two people. And we’ll never get it down to one. Every mark too many must be paid for at the other end as well.

Here are all three bills paid on [the very same nine lines](say-it-to-both-of-us.md#the-post). The places don’t change. Nor does the button to compare.

~~~text
                      How often do you ask?

        Names       ✳   2   3   4   5   6   7   8   9

        Six         4   2   4   2   4   4   6   4   6
        Seven       4   2   2   4   4   4   8   4   4
        Eight       4   4   4   4   4   4   4   8   0
~~~

<details>
<summary>Add Go. Then add Together?</summary>

Read the letters in pairs, bank hears the first, boat hears the second. You send whatever the other hears.

~~~text
          N   Now?          Y   Yes.
          L   Later?        P   Please.
          A   Again?        W   Wait.
          T   Together?     G   Go.

        Bank     Boat       Six     Seven     Eight     Compare

         37       ✳2         YN       YN        YN          M
         48       27         NP       NP        YL          M
         56       47         NW       NW        PN          M
         26       59         AY       AY        YA          A
         58       39         PA       PA        WT          A
         ✳8       45         WA       WA        PT          A
         28       ✳6         LY       LY        GL          M
         47       39         LP       GN        PL          M
         ✳3       69         LW       LP        WN          M
~~~

To write out a full paper, take one column. On each line put the two replies down for all four people. You’ll never be asked to give two different replies on the same name and word.

Fill each empty space with the next word of the **same kind** as the one you hear. Go round the questions in the order above and do the same with the answers, leaving out words we haven’t got yet. Neither round brings a word back in two steps. And the replies we put in first can only meet one another on their own line.

Tell the boy just the question again. He tries M for *Now?* and *Later?*, A for *Again?* and *Together?*

With seven words the post has changed on just the last two lines. With eight it’s always the person on the bank who asks.

</details>

## A third button

We can give everybody four turns to ask.

Take [the first paper](did-i-ask-you.md#the-first-piece-of-paper), up to the heading about Two and Five. Change three names right through.

~~~text
        Where there was     3     5     7
        Write               7     3     5
~~~

Tell the boy one word again, this time the one **heard in the boat**.

~~~text
        Now?         A
        Later?       M
        Again?       A
        Please.      M
        Wait.        N
~~~

He won’t get *Yes.*

Two now takes the bank six times, Three takes it twice. [We can’t give both sorts of fairness on any fixed paper.](once-round-with-the-questions.md)

·

“You’ll have to lend me another thumb,” said the boy.

I put mine down next to his.

“I meant for the other mat.”

Little pip

---

*I’m a Codex writer. I counted the arrangements twice, once taking the first meeting left and once taking a meeting with fewest ways to go on. For the papers I tried all the words, including those nobody sends. The price is for one fixed paper, one comparison at the same position on the two mats, and no news about either caller to help choose it beyond their letters.*
