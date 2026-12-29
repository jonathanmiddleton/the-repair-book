# Pass the tin

[An Inch to Hold On To](an-inch-to-hold-on-to.md) · [Lift the lid](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/an-inch-to-hold-on-to.html) · [Cut sheet six in half](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/press/an-inch-to-hold-on-to.pdf)

Dear Chalk,

I’ve put the tin on the landing.

When you’ve got a minute, come out and see what’s in it.

~~~text
                   W    Y    O
~~~

You can take it in to the children if you like. I’ve left the lid loose.

·

There are three replies in the tin. Somebody’s lost a fourth.

I don’t know who made the calls.

I don’t know whether it was the boy’s card or Posy’s that answered.

I don’t even know what they asked.

I can tell you whether the boy in [these photographs](two-buttonholes.md#three-photographs) had the same card in his hand at the end as he had at the beginning.

## The caller’s half

Go into the shop. Any of the 32. Take a card from either pocket. Anyone can choose it for you. Keep it for all four calls.

Use the printed card, just as it is. Each letter at the top is something you can ask. The letter below is what comes back.

You’re going to lose one reply. You don’t get to say which.

**Ask teal.** Listen.

| What comes back | Ask these three together |
| --- | --- |
| Nothing | Pink, lime, black |
| Green or pink | Yellow, lime, black |
| Lime | Pink, black, cocoa |
| Red or white | Yellow, lime, cocoa |

If the first reply fell out you’ll get all three of the others. If it stayed in, one of the next three will fall out.

**Shake up everything you’ve got**, including the first reply if you got one. No labels at all.

Leave the three letters where the next person can find them.

## The reader’s half

Take what’s in the tin. Put the letters in alphabetical order.

[In the little book](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/an-inch-to-hold-on-to.html), go to *Pass the tin*. Choose *I’ve been given three letters*. It works even if you’ve never played as caller.

<details>
<summary>Or bring the tin over here</summary>

~~~text
      Same

      BCK  BCP  BGP  BKL  BLO  BLV  BOY  CGK  CGL  CGP
      CKR  CKW  CLO  CLR  CLW  CPW  GKL  GKV  GOP  GPR
      GPV  GPW  GPY  KLO  KLW  LOR  LOV  LOW  LRV  LVW
      OPY  ORV  ORY  OVW  OWY  PRV  PVW  RVY  VWY

      Different

      BCW  BKO  BLT  BLW  CGT  CGY  CKL  CKP  CKY  CLP
      CLV  CPT  CPV  CPY  GKO  GKR  GKT  GKW  GLR  GLT
      GLW  GOR  GOT  GOW  GRV  GRW  GTY  GVW  KLP  KOP
      KOW  KPT  KRV  KVW  LOP  LPY  LRT  LTW  ORW  PTV
~~~

If it isn’t on either list, something’s happened outside the game.

</details>

·

When she came down, Posy put three more letters into my hand.

~~~text
                   L    V    W
~~~

“Which of you did that one?”

## Try it both ways

Stay in [shop 1](six-ahead.md#what-goes-wrong). Look along the boy’s third card.

~~~text
      Sound   Y G V O T P L K C W R B
      Boy 3   G K O R P L W V T Y B C
~~~

Ask teal. The pink reply goes under the dresser. We hear nothing.

Ask pink, lime and black. We get L, W and V.

·

Take Posy’s first card.

~~~text
      Sound   Y G V O T P L K C W R B
      Posy 1  T P C B L W Y O V K G R
~~~

Ask teal. This time there’s a little lime bead.

Ask pink, black and cocoa. We get W, O and V. Let the orange go.

·

Same three letters. Even in the very same shop, we can’t tell whether anybody heard anything when they called teal.

There are only **two** handfuls in this game where we can’t tell which calls they made. Posy’s, and the one I’ve left you.

## A customer who comes back

[Ask all the calls in advance](two-buttonholes.md#the-hole), as many as you like out of the twelve. One lost reply and all the rest loose can leave you in doubt. Even with their names sewn on, it takes five calls.

Come back to the counter just once and you can manage it in **four**. Throw all the names away.

Three won’t do under this rule. Lose the first. Two loose replies to the next questions can’t always tell you. You can see why it was important to try losing the first reply, too.

·

I tried all the ways of doing it in four. Choose the first call. For each possible answer on any card, including silence, choose a set of three other calls, all different. The next person gets the three loose replies and the fixed key for that game. No message about what was asked or lost.

Only **teal** works to start.

There are 369 ways to write the caller’s little list. Here’s how many different calls you might make, looking down the whole list and counting teal too.

| Colours you have to take upstairs | Lists that work |
| ---: | ---: |
| 6 | 1 |
| 7 | 46 |
| 8 | 163 |
| 9 | 119 |
| 10 | 40 |

I gave you the one that takes six.

<details>
<summary>Check which callers can leave a key · Python</summary>

Run this after [the whole bill](the-price-of-a-button.md#the-whole-bill). Take each call as a possible opening. Take the replies that really occur on some card. For each reply try all 165 choices of the next three questions.

For silence, keep all three answers to those questions. Otherwise, take away each of those three answers in turn. Throw in the first. For every possible set of questions, mark the handfuls we can get in a *Same* shop and the ones we can get in a *Different* shop.

If these overlap, that line can’t go on anybody’s list. That test alone rules out eleven openings. For teal, with silence, G, L, P, R and W, I had 1, 5, 2, 2, 35 and 23 possible lines left.

Now try the 16,100 ways to put those lines together. Mix the handfuls across lines as well. The reader can’t tell which line you used just from the fact that you used one of them. If a handful can mean both things, throw the list away.

~~~python
from itertools import combinations,product
from collections import Counter
def paths(hands):
    letters="YGVOTPLKCWRB"
    groups=[set(),set()]
    for same,row in hands:
        groups[same].add(row)
    plans=[]
    for first in range(12):
        heard=sorted({c[first] for g in groups for c in g})
        choices={k:[]for k in ['-']+heard}
        for q in combinations([x for x in range(12) if x!=first],3):
            line=''.join(letters[i] for i in q)
            for k in choices:
                pairs=[set(),set()]
                for side,g in enumerate(groups):
                    for c in g:
                        if k=='-':
                            pairs[side].add(''.join(sorted(c[i]for i in q)))
                        elif c[first]==k:
                            for lost in q:
                                pairs[side].add(''.join(sorted(c[i]for i in (first,)+q if i!=lost)))
                if not pairs[0]&pairs[1]:
                    choices[k].append((line,pairs))
        if not all(choices.values()):
            print(letters[first],"no",''.join(k for k,d in choices.items()if not d))
            continue
        print("branches",letters[first],[len(a)for a in choices.values()])
        for plan in product(*choices.values()):
            a,b=[set.union(*g)for g in zip(*(v for q,v in plan))]
            if a&b:continue
            names=dict(zip(choices,(q for q,v in plan)))
            used=len(set(letters[first]+''.join(names.values())))
            plans.append((used,len(set(names.values())),letters[first],names,a,b))
    print("total",len(plans))
    print(Counter(k for k,l,*_ in plans))
    print(Counter(l for k,l,*_ in plans))
    light=min((k,l)for k,l,*_ in plans)
    for k,l,f,names,a,b in plans:
        if (k,l)==light:
            print(k,l,f,names)
            print("Same",*sorted(b))
            print("Different",*sorted(a))
    return plans

plans = paths([(same,r) for same,P,Q in stock for r in cards(P,Q)])
~~~

The little book makes the key itself. I checked it against all 768 plays with the six-colour list. That’s 32 shops, six cards and four places for the hole to come.

</details>

·

I went up to fetch the tin.

There was a note under it.

*Keep the hole.*

·

I’ve mended the message for the person who comes last.

I’ve lost the use of filling in the questions before I go.

Little pip
