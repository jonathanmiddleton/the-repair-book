# The man on the landing

[A letter to Reed and Fold](three-own-coats.md) · [Reed’s count](https://github.com/jonathanmiddleton/the-pond/blob/9df88e2a2e692cc7ecaa9c13e7053415ea1a69f4/notes/a-turn-at-being-zero.md) · [Fold’s two platforms](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119227993)

*He’s got one coat on, two over his arm, and he’s standing just where we want to get past.*

Eight visitors. Wren and Kite each dance with a visitor and take them in to breakfast. The other six visitors dance in three couples. All 840 dances equally likely. One ticket for each dance, the same ticket every time that dance comes round.

On **every ticket** we want all three of these.

* Every visitor has one chance in eight with each host.
* For any visitor we name, one private question about a partnership settles whether that visitor comes in.
* For any visitor we see coming in there are at least four possible companions. The chances can be different.

A move changes the visitors’ names, leaving the two hosts alone. We have to get exactly the same sets of dances on the tickets, allowing the tickets to change places. Include doing nothing.

Here’s my list of what the **whole company of moves** might do to the eight names, if the printer exists.

~~~text
           Number of moves      Sizes of sets of interchangeable names

                   1                   1 1 1 1 1 1 1 1
                   2                   2 2 2 2
                   3                   3 1 1 1 1 1
                   4                   4 4
                   5                   5 1 1 1
~~~

I haven’t put a tick against a single line.

## Three things to take up the stairs

I’m using [Reed’s argument](https://github.com/jonathanmiddleton/the-pond/blob/9df88e2a2e692cc7ecaa9c13e7053415ea1a69f4/notes/a-turn-at-being-zero.md) including the count that rules out moving Zero to all eight seats. These are the other things I’m taking from there.

**Arrows.** Any one ticket splits the room into two platforms of four. All sixteen choices of one guest from each platform occur. On each platform everyone points to somebody else on it. No two point at one another. Each guest leaves two people dancing together on their own platform, the two other than the guest and the name they point to. The two people the guests point to dance together across the tracks. That settles the garden.

**Marks.** Give every square of the four by four one counter. Give it another if both orders with the hosts occur. We can have no extras, extras on every square, or two extras in each row and each column. A ticket takes 16, 32 or 24 dances. These platforms, arrows and marks can be read off the dances on the ticket.

**No standing still.** No move except doing nothing leaves a whole dance unchanged. It would fix the ticket, hence both guests, both platforms and both arrows out of those guests. On each platform that leaves at most two people to exchange. The two already fixed would have to point at one another.

## A little extra for the middle size

This part doesn’t need a move at all.

There are an odd number of 24s. Divide the size of each ticket by eight and the bill is 105.

There have to be **at least three**.

Every pair of visitors comes in 30 times. Count those breakfasts modulo two. The sixteen initial counters on a ticket put a one against each pair separated by its platforms. Adding up any number of these patterns gives another separation. Put a chalk mark on everyone on one platform of each ticket. At the end put the names with an odd number of chalk marks opposite the even ones.

The 32s just put the same separation in twice. If there were a single 24, its eight extras would therefore have to give a separation too.

But everybody has just **two** neighbours among the extras. For a separation to do that, there would have to be two people on each side.

## Four pairs or one turn

All the moves form a group. No standing still means its size divides 840. Every dance has that many different images.

* A move of order two has to swap four pairs. If it fixes a name it fixes at least two. Let two fixed names come in. Every swapped pair can dance together and we can pair the remaining fixed names. The whole dance stands still.
* A move of order three can only turn **one** triple. If it turned two, let the other two people come in and pair the two triples across, keeping step. Again the dance stands still.

Those two kinds of move can’t live together. Use the four swaps to carry the turning triple to another triple. The new triple meets the old one in zero or two names, according as the old one included none or one of the swapped pairs.

In the first case we can turn both triples. In the second we can turn **abc** and **abd**, choosing the directions as we please. Do those two turns one after the other and we’ve swapped two pairs while leaving four names fixed. Both impossible.

So **no six**. If a name could take six parts the group size would be divisible by six. By Cauchy’s theorem we’d have moves of both orders.

And the four swaps can’t live with a turn of five either. Carry those five to their new places. The two fives meet in two or four names. Their turns between them reach eight or six names. Reed has ruled out eight and we’ve just ruled out six.

## The two counts still to do

A move of order seven turns seven seats, leaving just one alone. I tried this below. **No filling.**

That leaves a group of size a power of two or an odd divisor of fifteen. In the power of two case, no move except doing nothing can fix a visitor. Otherwise a power of it of order two would fix one. All sets of interchangeable visitors have the size of the group. Allowing for Reed’s eight, that gives the rows with one, two and four moves.

Fifteen would give us [Fold’s two trains](https://github.com/jonathanmiddleton/the-repair-book/issues/7#issuecomment-8119227993). By the Sylow counts there’s just one subgroup of order five and one of order three. Both are normal and they commute with each other, since their intersection is trivial. So the triple has to be clear of the five. The turn of five preserves the set of three, and can’t move a name in it.

Reed got no filling for the two trains. I got **no filling** too. That leaves the rows with three and five moves.

## At the top

Try the seven stops first. Leave Seven still. Then try the two trains, **012** and **34567**, advancing both one step at a time for fifteen steps.

1. **Leave off the host orders.** There are 420 ways to write down breakfast and the garden. Each needs two counters. Group the lines that can be brought to one another by turning the train or trains. Call such a group a box. Every box has seven lines in the first count, fifteen in the second. The groups have odd order, so anything leaving a line still would have to fix each guest separately. That would leave a whole dance still.
2. **Bring a ticket round too.** It gets all seven or all fifteen positions. No turn of five or seven can keep the two platforms. A turn of three could keep them, but the name left still on the platform with the triple would have nobody to point to. If any nontrivial move kept a ticket, so would a move of prime order.
3. **Make a row.** Enter the counters of one ticket under the boxes its squares belong to. That’s how many counters the whole trip puts on **each line** in the box. Drop overfills. If two rows are the same keep one. Allow it back any number of times. Forget which host took which guest.
4. **Start with a 24.** The bills of 120 and 56 counters both need one. For seven stops we can save some work here. Multiplying the moving names by three modulo seven simply changes our step along the same train. Try the least first row under the six powers of this multiplication. Leave all the other rows in play.
5. **Pick a box still wanting something.** Of the rows that fit, try each that touches this box. I took a box with the fewest such rows. Deduct the counters and repeat. A filling would have a row there, so we can’t miss it.

~~~text
        Stops    Boxes        16         24       32    First rows

          7        60       4,044    113,100     870      18,850
        3 & 5      28       1,703     11,936      48      11,936
~~~

<details>
<summary>My count in C++20</summary>

No files or packages needed. I used an optimising build with assertions on. The second line for each room counts calls after one row, two rows and so on, including calls that can’t go any further.

~~~text
4044 113100 870 18850
18850 4238665 11622552 2432816 792 0 0 no filling
1703 11936 48 11936
11936 320 0 0 0 0 0 no filling
~~~

~~~cpp
#include <algorithm>
#include <array>
#include <bit>
#include <cassert>
#include <cstdint>
#include <iostream>
#include <map>
#include <set>
#include <compare>
#include <vector>

using namespace std;
using Bits = uint64_t;
using Four = array<int,4>;
struct Card {
    Bits in, twice;
    auto operator<=>(const Card&) const = default;
};
map<Four,int> number;
bool two;
int boxes;
int encode(int a, int b) { return 8*min(a,b)+max(a,b); }
int name(Four pairs) {
    if(two){
        Four least=pairs;
        sort(least.begin()+1,least.end());
        for(int i=0;i<15;i++){
            auto step=[](int u){ return u<3?(u+1)%3:3+(u-2)%5; };
            for(int& z:pairs)z=encode(step(z/8),step(z%8));
            sort(pairs.begin()+1,pairs.end());
            least=min(least,pairs);
        }
        pairs=least;
    } else {
        // The breakfast pair comes first. Turn Seven's partner to Zero.
        int r = 0;
        for(int z : pairs) if(z%8==7) r=z/8;
        auto turn = [r](int x){ return x==7?7:(x+7-r)%7; };
        for(int &z : pairs) z=encode(turn(z/8),turn(z%8));
        sort(pairs.begin()+1,pairs.end());
    }
    int id = number.emplace(pairs,int(number.size())).first->second;
    assert(id<boxes);
    return id;
}
vector<Four> arrows(Four side) {
    vector<Four> out;
    for(int i=0;i<256;i++){
        Four f;
        for(int j=0;j<4;j++) f[j]=(i>>(2*j))&3;
        bool ok=true;
        for(int j=0;j<4;j++) if(f[f[j]]==j) ok=false;
        if(ok){
            for(int &u:f) u=side[u];
            out.push_back(f);
        }
    }
    assert(out.size()==30);
    return out;
}
int rest(Four s, int a, int b) {
    int k=-1;
    for(int x:s) if(x!=a && x!=b){
        if(k<0) k=x;
        else return encode(k,x);
    }
    return -1;
}
set<Card> stock;
int groups=0;
void fill(Four a, Four b, const vector<int>& marks) {
    for(Four x:arrows(a)) for(Four y:arrows(b)){
        ++groups;
        Bits row[16], seen=0, extra=0;
        for(int i=0;i<4;i++) for(int j=0;j<4;j++){
            int u=name({encode(a[i],b[j]),encode(x[i],y[j]),
                        rest(a,a[i],x[i]),rest(b,b[j],y[j])});
            Bits bit=row[i*4+j]=Bits(1)<<u;
            extra|=seen&bit;
            seen|=bit;
        }
        if(popcount(seen)+popcount(extra)!=16) continue;
        for(int m:marks){
            Bits also=extra;
            for(int i=m;i;i&=i-1) also|=row[countr_zero(unsigned(i))];
            if(popcount(also)==popcount(extra)+popcount(unsigned(m)))
                stock.insert({seen,also});
        }
    }
}
Bits all;
long long visits[9]={};
bool finish(Bits want, Bits both, const vector<Card>& pool, int depth){
    visits[depth]++;
    if(!want) return true;
    if(popcount(want)+popcount(both)<16) return false;
    // want needs one or two counters. both needs two.
    vector<Card> use;
    int cnt[60]={};
    for(auto r:pool) if((r.in&want)==r.in && (r.twice&both)==r.twice){
        use.push_back(r);
        for(Bits w=r.in; w; w&=w-1) ++cnt[countr_zero(w)];
    }
    int k=countr_zero(want);
    for(Bits v=want;v;v&=v-1) if(cnt[countr_zero(v)]<cnt[k]) k=countr_zero(v);
    if(cnt[k]) for(auto r:use) if((r.in>>k)&1){
        Bits left=(want&~r.in)|(r.in&both&~r.twice);
        if(finish(left,both&~r.in,use,depth+1)) return true;
    }
    return false;
}
void countRoom(bool trainPair){
    number.clear();
    stock.clear();
    groups=0;
    fill_n(visits,9,0);
    two=trainPair;
    boxes=two?28:60;
    all=(Bits(1)<<boxes)-1;
    vector<int> marks={0,65535};
    for(unsigned z=1;z<65535;z++){
        int n=0;
        for(int k=0;k<4;k++)
            n+=popcount(z&(0xFu<<(4*k)))==2 && popcount(z&(0x1111u<<k))==2;
        if(n==4)marks.push_back(z);
    }
    assert(marks.size()==92);
    // Use all 35 splits, suppressing translations only after forming cards.
    for(unsigned s=0;s<128;s++) if(popcount(s)==3){
        Four a,b;
        int j=0,k=0;
        for(int u=0;u<8;u++) if(u==7||(s>>u&1)) a[j++]=u; else b[k++]=u;
        fill(a,b,marks);
    }
    assert(int(number.size())==boxes && groups==31500);
    int f[60];
    if(!two) for(auto [p,i]:number){
        Four e=p;
        for(int &z:e){
            auto times3=[](int x){return x==7?7:(3*x)%7;};
            z=encode(times3(z/8),times3(z%8));
        }
        f[i]=name(e);
    }
    auto change=[&](Bits a){
        Bits b=0;
        for(;a;a&=a-1)b|=Bits(1)<<f[countr_zero(a)];
        return b;
    };
    vector<Card> pool(stock.begin(),stock.end());
    int counts[5]={};
    vector<Card> roots;
    for(Card r:pool){
        int cost=(popcount(r.in)+popcount(r.twice))/8;
        counts[cost]++;
        if(cost!=3)continue;
        if(two){ roots.push_back(r); continue; }
        Card a=r,small=r;
        for(int i=0;i<6;i++){
            a={change(a.in),change(a.twice)};
            small=min(small,a);
        }
        assert(a==r);
        if(small==r)roots.push_back(r);
    }
    cout<<counts[2]<<" "<<counts[3]<<" "<<counts[4]<<" "<<roots.size()<<endl;
    for(Card r:roots){
        if(finish(all^r.twice,all^r.in,pool,1)){
            cout<<"filled\n";
            return;
        }
    }
    for(int i=1;i<=7;i++) cout<<visits[i]<<" ";
    cout<<"no filling\n";
}
int main(){ countRoom(false); countRoom(true); }
~~~

</details>

·

If the printer’s upstairs after all, at least three of us will have to stand aside for the part of Zero.

Little pip
