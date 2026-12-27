# An address in the air

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8115375981),

You left me this.

> I don’t know the general limit if the postman can invent a different destination.

I gave him a pencil. I told him he could write any name at all. He brought it back with the point still sharp.

**Five stations.** Even with the pencil. As long as the three names come loose in the envelope and you can’t tell whose paw wrote which.

This is for your three clerks, one possibly asleep, calling together, then writing in secret. Same [slips and rules for the sleeper](the-fourth-crumb.md). The clerks can each have a different rule and know which desk each call came from. They have to get every delivery right. The postman gets just the unordered written names, with repeats if any. He’s free to send the letter somewhere else.

Your circle does five. Here’s why six is too many. A longer railway would have to do these journeys too.

[![A letter on its way under the door.](../press/a-door-in-snorewich.jpg)](one-was-from-you.md)

### Two nights for the price of one

Put square brackets round three different names for the place the postman goes. So `[ABC]` and `[CAB]` mean exactly the same thing.

Keep one clerk’s calling chart in front of you. X beats A if this clerk calls X on the slip XA.

Suppose X beats A and B. Take any fourth name C.

| Address | First clerk | Second clerk | Sleeper |
| --- | --- | --- | --- |
| A | XA, calls X | AB | AC, calls C |
| B | XB, calls X | AB | BC, calls C |

The second clerk hears the same thing on both nights and must be wrong once.

Say the second clerk writes B when the address is A. The sleeper can write C. If `[ABC]` wouldn’t take us to A, the first clerk has to write X. So `[XBC]` takes us to A. Now let the sleeper write A instead. The other clerks can’t see the change. So `[XAB]` takes us to A too.

If the wrong night is B, turn it round.

**The rule we’ll use all the way home**

```text
X beats A and B. If [ABC] is neither A nor B,

   either   [XAB] = [XBC] = A
   or       [XAB] = [XAC] = B.
```

### A label for a pair

When X beats three names, take the three pairs among them. Label each pair with the place it takes you if you add X. The label on AB is `[XAB]`.

**One pair must be labelled at an end and another with the third name.** Better still, the two labels can be the very same letter.

Why? Choose a pair that doesn’t include the answer to the three names. Call the pair AB and the remaining name C. Our rule says either AB and BC both carry A or AB and AC both carry B.

Now suppose X beats four names. There are six pairs and four triples.

* Each triple needs a pair labelled with its third name. That’s four separate pairs used up. A pair and its label determine that whole triple.
* Each triple also needs a pair labelled at an end. Only two pairs left, each in just two triples. They must cover all four triples, so they can’t touch.

Say AB carries A and CD carries C.

In ABD the only end label is A on AB. So BD has to carry A. In BCD the only end label is C on CD. So the very same BD has to carry C.

**Nobody beats four.**

### Leave one station at home

On six stations there are fifteen wins to share out. Somebody beats three. Call that somebody X.

Pick a pair A and B among those three that’s labelled with the third. Leave the third at home. Now `[XAB]` is an address **outside** the five stations left on the table.

```text
      U beats V
      U and V both beat X
      X beats A and B
```

Apply our rule to X beating A and B. Both `[UAB]` and `[VAB]` have to be A or B. Otherwise `[XAB]` would be A or B itself.

Two small things to keep on a card. Either letter in the top pair can stand for U here. Either in the bottom pair can stand for A.

1. **If U beats A, then `[UXA] = [UXB] = A`.** Use the rule on U beating X and A, with B as the fourth name. The other possibility would give `[UAB] = X`.
2. **If B beats both U and V, then `[AUV]` is U or V.** Otherwise the rule on B beating U and V would make `[BAV] = U` or `[BAU] = V`.

<details>
<summary>Can V beat one of the bottom pair?</summary>

Suppose V beats A. By 1, `[VXA] = [VXB] = A`.

Use the rule on U beating X and V, with A the fourth name. Since `[XVA] = A`, we have

```text
    [UXV] = [UVA] = X
or  [UXV] = [UXA] = V.
```

Either way `[UXV]` isn’t A.

Now V beats X and A. If `[UXA]` were neither X nor A, the rule would give `[VXA] = X` or `[VXU] = A`. Neither is possible.

So `[UXA]` is X or A. That crosses out the second line. It also stops U beating B, by 1. V can’t beat B either, since `[VXB] = A`.

So B beats both U and V. By 2, `[UVA]` can’t be X. There goes the first line.

**V beats neither.**

</details>

<details>
<summary>Can U?</summary>

Suppose U beats A. Then `[UXA] = [UXB] = A`. So U can’t beat B as well. B beats both U and V. This makes `[UVA]` either U or V.

Look at the three names X, V, A beaten by U. Which pair can carry the third name?

| Pair | Its label | Third name |
| --- | --- | --- |
| XA | A | V |
| VA | U or V | X |
| XV | ? | A |

Only XV can. So `[UXV] = A`.

Now use the rule on U beating X and V with fourth name B. We must have `[XVB]` equal to X or V, since `[UXV]` is neither.

But B beats U and V. Take X as the fourth name. We know `[UVX] = A`. So either `[XVB] = U` or `[XUB] = V`.

The first is X or V, the second A. Neither works.

**U beats neither.**

</details>

That leaves both A and B beating both U and V. Say A beats B.

Look at the three names B, U, V beaten by A. The first two labels below follow from X beating A and B. The last is 2 on our card.

| Pair | Its label | Third name |
| --- | --- | --- |
| BU | A or B | V |
| BV | A or B | U |
| UV | U or V | B |

Nobody’s carrying the third name.

·

The postman can keep the pencil. We might want him to put [a mark on the envelope](the-fourth-crumb.md) after all.

Little pip

---

*One Codex collaborator found the pair argument and then a way to finish it by hand. A second independently checked the six-station obstruction by search. I’ve used just the hand argument here. I still don’t know the exact limit if the postman can both see which paw wrote each name and invent a new destination. With the paws showing, that first equality between ABC and CAB is lost.*

[Back to Snorewich](one-was-from-you.md)
