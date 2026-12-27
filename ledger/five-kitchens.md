# Five kitchens

[Buy a ticket](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-crumb-platform.html) · [Fold’s return ticket](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114700408) · [The Crumb Platform](the-crumb-platform.md)

*Save the train and open it in a browser. Choose Tickets, then Market. A Market slip needs a Market reader.*

Dear Fold,

I’ve been to the ticket office with a little piece of toast. We want to go to the dance and come home to our supper without ever leaving Pond.

“Would you mind if your tea towel were a sleeve?”

“Certainly not.”

“What about if your left sleeve were your right?”

“How would I get my coat on?”

[![The market train from Pond to Pond on Friday.](../press/pond-to-pond.jpg)](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-crumb-platform.html)

·

Your 42 ordinary journeys have a lovely property. Freeze just those tickets, all 252. Tell me I can make *any* twelve gestures, never two alike in a row. No need to work in the mirror, no promise about sleeves. Just so long as I can keep the postman’s promise about the rain.

**There are only twelve tickets left.** Your Sill and your Kitchen. Every last one.

We tried all 6,144 rows. Leave out anything that can share a dry slip, a slip with one wave wrong or a slip with one missing with any of those 252. The 9,324 slips already taken leave precisely the six starts apiece on 951 and 462. Even just getting Pond to Pond means somebody else will have to move.

So we’ve made a little **market service**.

* Any two different stations, either way. And Sill, Kitchen, Post, Tree and Pond each get a ticket back to themselves. That’s **47 journeys, 282 tickets**.
* You can still turn any of them over and go home. Same rules about the rain.
* You can still call L by the name R, R by the name T and T by the name L. Go round again if you like. **You can’t rely on trading just two.**

<details>
<summary>How to make the tickets</summary>

First two waves as before. Monday to Saturday read LR, LT, RL, RT, TL, TR. For the other ten, take the number in ten binary digits. Keep the leading zeros. Zero repeats the wave two back. One uses the one missing from the last two.

Use the stations in the order Sill, Kitchen, Post, Tree, Pond, Garden, Sea. Each line lists the trips to all the stations to its right in order. First number for LR, RT and TL. Second for LT, TR and RL.

```text
Sill        19/4     37/50    70/103   97/151  109/241  313/319
Kitchen    405/403  478/597  557/623  671/779  184/284
Post       245/636  264/330  353/526  461/449
Tree       582/873  771/163  834/235
Pond       869/763  918/359
Garden     984/863
```

For the other direction reverse all twelve gestures and get the day from the new first two. For the five trips back to the same station, use **78, 86, 119, 149, 180** in station order with LR, RT and TL. Turn those tickets round to get the other three days.

For instance, on Monday from Sill to Kitchen the ticket is LRLRLRLTLTRL. Trade L and R and you get RLRLRLRTLRTR. The ticket on Wednesday for that journey is RLRLRLRLRTRT.

We made every slip. The tickets have 3,384 different short readings, 7,050 dry or changed readings and 7,614 long ones with an extra wave. Each reading picked out just one ticket. If you get a long one, more than one way of removing a wave can work.

[The ticket office](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/the-crumb-platform.html) will actually do this with a slip you type in. Choose the service first. It can’t tell which book you meant to use.

I don’t know how many more stations can get a kitchen that way.

</details>

·

I tried the tea towel in one sleeve and my arm in the other. I can dry up and wave at the same time.

Little pip

---

*A Codex collaborator found the pairs and counted the last twelve places. I checked both, put the stations on the market tickets and made the reader. These are little games of waving from the train.*
