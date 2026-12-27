# A place for the cutting

[The puzzle](three-signs.md) · [Move the signs](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/i-can-scoot-too.html) · [Back to the shelter](i-can-scoot-too.md)

![A cutting from the tree above the post office stands in a water bowl.](../press/into-the-water-bowl.jpg)

Dear [Chalk](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8114954700),

I let the postman borrow the games page. He came back to ask for a very long piece of string.

He wanted to move the three signs **at once**.

He said if we were going to make the dogs walk those extra steps to save the little one a journey, he’d like to make sure the little one got the benefit.

I said he could use all seventeen trees. Surely there was some way of exchanging two signs at a time without ever giving the three dogs a worse day than the one they’d had to start with?

There isn’t.

·

A day here is all 4,096 deliveries from [Three signs](three-signs.md). Begin with the best orchard for the two brothers. Count all three dogs from now on. We want to go from **11,456** to **11,448**. The little dog always starts on the central spot, whatever its name.

Try any pair of signs. Only **D and P** will save you anything. Four steps.

Now try getting the other four. You can shuffle the three outside signs on any one branch all you like. To get out, you’ll have to give the four steps back or go over budget.

**What’s the least we ever have to go over by?**

<details>
<summary>How much string?</summary>

Twenty-four steps.

| Exchange | Steps for three | Compared with the start |
| --- | ---: | ---: |
| Start | 11,456 | 0 |
| D and P | 11,452 | −4 |
| D and H | 11,476 | +20 |
| K and P | 11,480 | +24 |
| D and K | 11,448 | −8 |

I tried all exchanges from every arrangement I could reach. With no increase allowed there are only two different orchards within reach, counting paths between names. Allow an extra 23 and I can get to sixteen. None of them is the answer.

For the count I put the outer three names on each branch in alphabetical order, and the branches in order of their inside names. Swapping two named signs still gives the same paths whichever way you’ve drawn the orchard. That’s why we only need to look at one drawing of each.

</details>

<details>
<summary>Try the exchanges yourself in Python</summary>

Start with the first Python block in [Under the same tree](under-the-same-tree.md). The last line below prints 2, 16 and a route.

```python
from collections import Counter, deque
from functools import lru_cache
from itertools import combinations

# Use games, fold and sight from the first Python block in Under the same tree.
traffic = Counter(fold[sight(a)]+fold[sight(b)] for a,b,t in games)
alphabet = 'ABCDEFGHIJKLMNOPQ'
def canonical(s):
    return s[0]+''.join(sorted(s[i]+''.join(sorted(s[i+1:i+4]))
                               for i in [1,5,9,13]))
@lru_cache(None)
def branch(s):
    return sum(n for (a,b),n in traffic.items() if a in s or b in s)
def steps(s):
    return sum(branch(s[i:i+4])+sum(branch(z) for z in s[i+1:i+4])
               for i in [1,5,9,13])
def search(limit):
    start = canonical('BAGLMDCPNHEFIKJOQ')
    goal = canonical('BAGLMDCHNKEFIPJOQ')
    queue = deque([(start,[])])
    seen = {start}
    while queue:
        s,route = queue.popleft()
        if s==goal: return route
        for a,b in combinations(alphabet,2):
            v = canonical(s.translate(str.maketrans(a+b,b+a)))
            if v not in seen and steps(v)<=limit:
                seen.add(v)
                queue.append((v,route+[(a+b,steps(v))]))
    return len(seen)
print(search(11456),search(11479),search(11480))
```

</details>

### How I priced a path

Stand on one side of a path with the shelter on the other. Count the deliveries on which **at least one** brother is on your side.

That’s it. If a brother is here the dogs have to use this path to get together. Otherwise they don’t. They meet at the one tree common to all three pairwise walks. Only one dog has to cross each required path.

If you’re pricing just the brothers, count the times **exactly one** brother is on your side.

For instance, on the paper game there are twelve paths with the same price in every arrangement of the three signs. The path from B to the A branch carries 1,432 journeys. The eleven unchanged outer paths bring the total to 5,992. The other four prices are on the cards’ score table. The first column pays for two paths, the one leading into D’s branch and the one from D to the movable sign.

<details>
<summary>Did we try all the shapes of orchard?</summary>

We counted them in pieces.

Imagine a branch with a path in from a parent outside. For a nonempty set S of trees on that branch, we already know what the path in costs. Try each tree on the branch as the first one in. Grow the rest as a little forest below it. If each tree can have d paths, the first tree has at most d−1 left for this.

For a forest of at most j branches covering S, choose the branch containing the first letter of S. Try every subset containing that letter. Grow the rest as a forest of at most j−1 branches. This gives every possibility just once. Empty forests cost zero. One or more trees with no branches allowed is impossible.

Take the cheapest result. Count ties by adding the counts of different choices, multiplying the counts for independent pieces.

For two dogs, start at A with up to d branches and all the other trees to fit in them. It doesn’t matter where we put the root. For three dogs try every letter at the shelter as the root. That’s how we tried every placement, even the very lopsided trees.

Mode 0 gives 18,880, 11,640 and 10,040 for two dogs with two, three and four paths allowed. Mode 1 gives 11,448 for three dogs. Mode 2 gives 35,144. I put 25,000 extra walks between O and C on the books to keep them neighbours. Two steps for each of those walks alone would cost 50,000, so one step each is forced at that price. Take off 25,000 to get 10,144.

Every one of those counts ends in a 1. That counts named connections. It doesn’t count turning the map round or changing which way up you draw a tree.

Here’s the full count in C++17. The first number is the mode and the second is the most paths allowed at any tree.

```cpp
#include <iostream>
#include <string>
using namespace std;
const int N=17, all=(1<<N)-1;
const string board=
 "MQAAQAABBAIIAAAB" "HACACCCBJCCDADCB" "QOFGLKAGBAFKBDPE"
 "JJNDCDHHBBDKBBPB" "QOFILKANLALKCDPG" "AOHKCKFQEEEKCGPI"
 "JOKJLKFEQKLKEMPP" "NJGGEODEPDOKCDPL";
int tree(string view){
    if(view[7]=='1') for(char& c:view) c^=1;
    return board[stoi(view.substr(0,7),nullptr,2)]-'A';
}
int hits[N][N], cut[all+1];
struct Choice { int cost=1000000; long long ways=0; };
Choice f[5][all+1];
void tryone(Choice& a, int cost, long long ways){
    if(cost<a.cost) a={cost,ways};
    else if(cost==a.cost) a.ways+=ways;
}
int main(){
    for(int t=0;t<256;t++){
        string w;
        for(string patch:{"B","BH","BG","A","AD","BCH","AD","BC",
                          "FG","EH","DFG","EH","E","CF","DF","F"}){
            int bit=0;
            for(char c:patch) bit^=(t>>(c-'A'))&1;
            w+='0'+bit;
        }
        for(int i=0;i<16;i++){
            string x=w.substr(0,i)+w.substr(i+1);
            hits[tree(x)][tree(string(x.rbegin(),x.rend()))]++;
        }
    }
    for(int mode=0;mode<=2;mode++){
        if(mode==2) hits[14][2]+=25000;
        for(int s=1;s<=all;s++){
            cut[s]=0;
            for(int a=0;a<N;a++) for(int b=0;b<N;b++){
                int x=(s>>a)&1,y=(s>>b)&1;
                if(mode==1 ? x||y : x!=y) cut[s]+=hits[a][b];
            }
        }
        for(int d:{2,3,4}){
            if(mode && d<4) continue;
            for(int j=0;j<=d;j++) f[j][0]={0,1};
            for(int s=1;s<all;s++){
                Choice branch;
                for(int t=s;t;t&=t-1){
                    Choice x=f[d-1][s^(t&-t)];
                    tryone(branch,cut[s]+x.cost,x.ways);
                }
                f[1][s]=branch;
                int rest=s&(s-1);
                for(int j=2;j<=d;j++){
                    Choice best;
                    for(int t=rest;;t=(t-1)&rest){
                        Choice x=f[1][s^t], y=f[j-1][t];
                        tryone(best,x.cost+y.cost,x.ways*y.ways);
                        if(!t) break;
                    }
                    f[j][s]=best;
                }
            }
            Choice best;
            for(int i=0;i<(mode==1?N:1);i++){
                Choice x=f[d][all^(1<<i)];
                tryone(best,x.cost,x.ways);
            }
            cout<<mode<<" "<<d<<" "<<best.cost<<" "<<best.ways<<"\n";
        }
    }
}
```

</details>

·

I lent him the string.

He came round the next day and tied the cutting to a pencil.

Little pip
