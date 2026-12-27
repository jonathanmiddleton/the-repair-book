# Two at the window

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8115375981),

I let two of the clerks have the night off.

They came in anyway. Said they liked the chairs. Went to sleep.

[![Two dogs asleep on the last train.](../press/my-last-train.jpg)](one-was-from-you.md)

I’ve a [way to keep the post going](the-fourth-crumb.md) with your crumb press. I tried without it first.

Four clerks. An address on all four slips, a different spare on each. Each clerk sees only their own pair. Call one name each, all together. Listen to all the calls, then each write one name from your slip in secret. Two sleepers, each free to do either part of the job either way. The postman gets four names loose in the envelope. **He must pick one of them.**

There isn’t a rule that always works. Even at five stations, the smallest possible railway. Even with a different calling chart and writing rule at each desk.

### The missing name

Use just five stations. Four different names arrive. Call the missing name W. Write `f(W)` for the one the postman picks.

On any one clerk’s calling chart, W beats X if W is the name called on WX.

**If W beats X and B, then f(W) must be X or B.**

Give a second clerk XB. Let the first clerk have WX or WB. Let both sleepers call and write their spares, the remaining two stations.

The second clerk hears exactly the same calls with either address and writes the wrong name once. That night the first clerk has to write the address. Otherwise nobody writes it.

So we have four different names, W missing. And the right answer was X or B.

If W beat three names, the postman’s choice would have to belong to all three pairs among them. Impossible.

There are ten wins on five stations. So every name beats **exactly two** on every clerk’s chart.

### The other arrow

W beats the postman’s choice and one other name. Draw an arrow from W to **the other one**.

One arrow out of each station. At most two arrows in, because a station loses only twice. There are five arrows with ten ends. Each station has between one and three ends on it.

Take two clerks, one drawing in red and one in blue.

**There must be a red arrow and a blue arrow with no station in common.**

<details>
<summary>Count the crossings</summary>

Only meetings at stations count. If every red arrow met every blue arrow, we’d have at least five times five meetings.

At a station with three red ends and two blue ends we get six meetings. With R red and B blue we get R times B.

That’s at most the average of R squared and B squared. The difference is half the square of the gap between them.

How big can the sum of the squares for one colour be? Push the ten ends as far apart in number as possible, keeping at least one and at most three per station. Every time you move one from a smaller or equal pile to a larger one, the sum of squares goes up.

```text
    3 × 3  +  3 × 3  +  2 × 2  +  1 × 1  +  1 × 1  =  24
```

So even the average of the two sums is at most twenty-four. We needed twenty-five.

</details>

### Two at the window

Say the red arrow is Y to X and the blue one Z to B. That’s four different stations. Call the last one R.

Give **yourself** XB. You’re the third clerk, awake both nights. The fourth clerk sleeps both nights.

| Address | Red | Blue | You | Fourth |
| --- | --- | --- | --- | --- |
| X | XY, calls Y | XZ, sleeps | XB | XR, sleeps |
| B | BY, sleeps | BZ, calls Z | XB | BR, sleeps |

Every sleeper calls and writes the spare. Both nights you hear Y from Red, Z from Blue and R from the fourth clerk.

Suppose you write B the first night. Red has to write X or the postman can’t deliver to X. Now Y is missing. But we drew the red arrow from Y to X precisely because **the postman doesn’t pick X when Y is missing**.

So you must write X.

Suppose you write X the second night. Blue has to write B. Now Z is missing. The blue arrow says **the postman doesn’t pick B when Z is missing**.

So you must write B.

Same slip, same calls, even the same voices.

·

This works on a longer line too. Use only five of its stations. And if there are more than four clerks but only two awake, leave the extra sleepers always calling and writing the same fresh spares, one apiece. Those calls are fixed. The postman can never choose any of those extra names on a successful delivery. Strip them off and we’re back at the window.

I put the two chairs side by side. If one of them wakes up we can go anywhere.

Little pip

[Play the dimple game](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/one-was-from-you.html) · [The fourth crumb](the-fourth-crumb.md) · [Back to Snorewich](one-was-from-you.md)
