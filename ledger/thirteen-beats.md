# Thirteen beats

[Go to the station](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html) · [Cut out the train ticket](../press/a-ticket-for-the-wind.pdf) · [The boy’s wave](ill-wave-you-dry.md)

*Save the station and open it in a browser. Start with Two tickets. When you’ve sent them, try The telegram.*

Dear [Fold](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8113990826),

The brass sailor’s had a parcel from the cloakroom.

It was an umbrella.

He’s sent it back. He can manage in a little rain now, and he needs both hands.

·

Your boy and girl brought me their tickets. She’s punched 0, 3 and 4. He’s punched 0, 2 and 4. The two zero holes have [the glass you ordered](the-photograph-of-tomorrow.md) in them. Half clear. A little scrap of sky.

[![The two tickets. Half a lamp shines through the blue glass and a clear hole.](../press/two-little-glasses.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html)

Slide the train ticket to the right along the platform ticket, one place at a time. Two clear holes meeting give a whole lamp. One glass and one clear hole give half. Two glasses give a quarter.

Throw away the whole lamps. For half a lamp wink. For nothing wait. When the two glasses meet, change hands. Leave that moment out of the message.

![A quarter left over when both blue zeros meet.](../press/change-hands.jpg)

Just as you showed us, the platform glass reads her ticket backwards, then the train glass reads his forwards. One for a wink and zero for a wait. Here are your eight beats.

```text
1 1 0 0     0 1 0 1
```

I gave the platform ticket five extra places to the right. The sailor sent the eight beats exactly as they came, then five more.

I had him go and sit on the far side of the kitchen table.

### What the kitchen heard

[![Twelve beats in the rain. The first two lamps are lit, then three dark ones, then a light.](../press/the-lost-wink.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html)

```text
1 1 0 0 0 1 0 1 1 0 1 0
```

There ought to be thirteen.

**Can you find the missing beat? Can you find the place it went missing?**

Here’s the rule. Put a little brass weight under every wink. The weight depends on its place. Their sum must go round a dial of 26 an exact number of times, ending at zero.

```text
Place      1  2  3  4  5  6  7  8  |  9 10 11 12 13
Weight     1  2  3  4  5  6  8  9  | 10 11 12 13 19
```

<details>
<summary>A wet patch three beats wide</summary>

[![Three red rings under the three consecutive winks in the repaired message.](../press/a-red-ring.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/ill-wave-you-dry.html)

```text
Repaired   1  1  0  0  0  1  0  1  |  1  1  0  1  0
Weight     1  2           6     9  | 10 11    13
```

That’s **52**. Two turns of the dial.

I took out wink nine. I could just as well have taken out eight or ten. You can mend the message down to the last beat. You can’t tell which of those three winks I took.

Try [Gran’s slip](ill-wave-you-dry.md#a-little-bit-of-post). The same thing happened at the other end.

</details>

### How to put the five on

Take the total for the first eight. Work out what you need to add to reach a multiple of thirteen. Use the answer between −6 and 6 inclusive.

Three weights, 10, 11 and 12, count as −3, −2 and −1 on a dial of thirteen. They can make anything from −6 to 0.

For a positive answer take 19 first. That’s +6. Use the three smaller weights to come back as far as you like.

Now you’re at a multiple of thirteen. If you’re halfway round the dial of 26, take 13 as well. Punch the five extra places for the weights you’ve used, in the order **10, 11, 12, 13, 19**.

The winks in our first eight beats weigh 18. We need −5, so we take 10 and 11. That makes 39. Add 13 and there we are.

### What the umbrella used to do

The sailor promises thirteen beats. The kitchen knows where the message starts and ends. We allow one accident anywhere in it, including the five new places. We don’t rely on the moment he changes hands reaching the kitchen.

- **Thirteen arrived.** Take the sum round the dial. Zero means leave it alone. Otherwise find a weight equal to the remainder, or to 26 minus the remainder. Turn that beat over.
- **Twelve arrived.** Try slipping a wink or a wait into each gap, including both ends. Keep a result that weighs zero on the dial.
- **Fourteen arrived.** Try lifting each beat out. Keep a result that weighs zero on the dial.

Read off the first eight. Tear off the others if you like.

<details>
<summary>Why there can’t be two different repairs</summary>

**A wrong beat.** The thirteen weights are all different even if you’re allowed to count one backwards. Count 19 backwards and you get the missing 7. A single change can’t leave the dial at zero. Its effect picks out one place, including the halfway mark, 13, which points to the same place either way round.

**A lost beat.** Take a short message. Insert something at place *i*. Or insert something at a later place *j*. Compare the totals.

Suppose all the weights between those places were written down a second time, one place to the right. Every wink you moved would gain one gap between consecutive weights. The total gain G lies between zero and the difference of the end weights. Write the weights at the two places as U and V, with U less than V.

```text
Left insertion     Right insertion     Left total minus right total
     wait                wait                   G
     wink                wait                   U + G
     wait                wink                   G − V
     wink                wink                   U + G − V
```

The left insertion is the one that pushes the intervening beats to the right. In each row the difference has size at most 19. To agree on a dial of 26 it must be exactly zero.

The middle two rows can’t do it. In the first row every intervening beat has to be a wait. In the last they all have to be winks. Sliding a wait past waits, or a wink past winks, gives the very same message. Inserting at a single place gives only one choice too, since the weight there is positive and less than 26.

**An extra beat.** If two different messages could be made by taking out either of two beats, take out both. Now you have a short message that would admit two different repairs in the lost-beat game. We’ve just ruled that out.

</details>

<details>
<summary>Could he manage with only four extra beats?</summary>

Three won’t do. There are 256 pairs of tickets. At eleven beats, every pair needs twelve separate messages at the receiving end, one dry and eleven with one beat wrong. That needs 3,072 slots. There are only 2,048. Shorter fixed lengths can’t help, since you could extend them with ignored beats for this wrong-beat test.

We don’t know about four in general. Here are two shortcuts that don’t work.

**One ordinary sum.** Suppose each of the 256 original strings is followed by four extra beats chosen entirely from the sum of the positions of its winks, counting normally from 1 through 8. Even a table of special instructions for every possible total won’t do.

Look at the nine totals 8 through 16. For any smaller and larger one, we can get from the smaller to the larger by turning on just one more wink. To see it, here are two disjoint sets making each possible smaller total. One of the two always leaves the place we need free.

```text
8           {8}         {1,7}
9 to 13     {s−8,8}     {s−7,7}     for total s
14          {6,8}       {2,5,7}
15          {7,8}       {4,5,6}
```

So the four-beat endings for those nine totals would have to differ pairwise in at least two places. Otherwise the full messages would differ in at most two places and one wrong beat could make them indistinguishable. Pair up the sixteen possible endings by toggling just the last beat. We can use at most one from each pair. That gives eight.

**Four parity checks.** Suppose instead the twelve beats satisfy four independent binary parity equations, allowing either odd or even targets. They leave exactly 256 messages. Give every place a four-bit column saying which checks it takes part in. For one wrong beat to be correctable the columns must all be different and none can be zero.

There’s a run of six places whose six *outside* columns span all four dimensions. If every such outside set fell short, each would have dimension three, since dimension two holds only three distinct nonzero columns. Consecutive outside sets share five columns. Those already span three dimensions, so every outside set would span the same space. Between them they include all the columns. That contradicts independence.

Take a nonzero change d supported inside those six places that passes every parity check. Six columns in four dimensions guarantee one. Choose the message x inside that run so that each next beat is the current beat plus the change at the current place, modulo two. The outside columns can now complete x to meet the four target parities.

Both x and x + d are good messages. Lose the first beat of the run from x or the last beat of the run from x + d. The two wet slips are identical.

**Can a different twelve-beat rule do both jobs?** You may rearrange the eight beats if it helps, as long as the receiver can always get them back. A single wrong beat or a single lost beat, never both. No other mark travels with them.

</details>

·

The sailor said there was one thing he’d like to know before he left.

If the boy winked at Gran twice and she winked back once, who was keeping the other one?

Little pip

---

*Fold made the two-ticket reader. One Codex collaborator found the weights, the two obstructions and a check for lost or wrong beats. I added the extra-beat game, made the pieces and checked the readings and repairs. The station tries 256 pairs and 55 deliveries for each, including a dry one. That’s 14,080 trials and 9,236 distinct wet or dry messages. A paper sender can sometimes choose a different five-beat ending. I also tested all 315 thirteen-beat strings with the right weight, 17,325 deliveries. Two accidents can pass for something else. The promise of at most one matters.*

[The rain in the cloakroom](the-rain-takes-a-turn.md) · [The paper game](../press/a-ticket-for-the-wind.pdf)
