# Counting Cups

[Please Tonight](please-tonight.md) · [A Spring Blind](a-spring-blind.md) · [Change the book](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/please-tonight.html)

Dear Six,

I came to ask how many.

You said, “One.”

And then I did a very silly thing. I went home and set the table for Twelve.

·

I’ve got two of your address books here. I can see where you’ve changed your mind. I’d like to know if I can make you give me **two different answers to ‘how many?’** by having you use one book and then the other.

I’ll keep the same promises for both. The swallow sees the same two lists on any given try. She just looks the address up in the other book.

## Two experiments

Open [the night mail](https://github.com/jonathanmiddleton/the-repair-book/raw/refs/heads/main/theatre/please-tonight.html). In **Post office** leave Book 1 in place. Open **Can two books count alike?**

**Book 3.** Let everybody sign at the earliest opportunity. Book 1 gives the feather to Twelve. Book 3 gives it to Fourteen. Switch between them.

Those books disagree in eight squares. Every time Midnight and Two have both signed by the first look, Book 1 says Twelve and Book 3 says Fourteen.

Try to get two different counts out of them. Take the blind off if you like.

Under Twelve’s cup and under Fourteen’s, Midnight and Two have the same start. They’re both sitting on empty cups. If they both sign early on one of these journeys they both sign early on the other. We lose Twelve exactly when we gain Fourteen. The other three trials can’t change whether they fit. You’ll always get the same count.

**Book 2.** This time look at the last two columns of every group of three. They’ve changed places. Tell everybody to wait till the last call with just two exceptions.

* Eight signs at once if he has the feather.
* Midnight signs on the second visit if she can read *come*.

Let Midnight read it. Give them all clear glass.

| Start | First look | Second look | Square | Book 1 | Book 2 |
| --- | --- | --- | ---: | --- | --- |
| Eight | come | come Stay | 42 | Midnight | Eight |
| Anywhere else | blank | blank | 9 | Two | Two |

Two on his own. Two and Eight together.

The sample promises in the carriage can say a little more about what to do in cases we never see. They give exactly this experiment.

## Why a loose catch didn’t help

With the [five tickets](please-tonight.md#off-you-go) there’s always one morning on any of the fourteen books. Fold A away and they can give you two mornings or none.

**All fourteen still agree on the count** for any one set of promises. Even when they give you the wrong number.

Take Books 1 and 2. The tab can only affect what happens after Two has signed. When he signs on the first visit the books already agree on the address. When he leaves it till later the tab can’t affect either list the swallow gets. So in the *difference* between the counts we can lay A flat again. That difference is zero.

The same argument works for every odd book paired with the next even book. Within the seven odds, or the seven evens, we have a guarantee even with clear glass. Here it is.

## A test before anybody signs

Take any two books, even two that aren’t any good. No need to check the twenty directions. At every square write five little numbers. For each guest write

* **+1** if they get the letter only in the first book,
* **−1** if only in the second,
* **0** otherwise.

For each guest divide the 72 schedules into piles by **exactly who has signed just before that guest’s first visit**.

> The books give the same count for every set of promises, even with clear glass, exactly when each guest’s own number is constant in each of their piles.

Midnight has one pile, Two has two. Twelve has four, Fourteen eight, Eight sixteen.

**Why it works.** Make one extra trial with every cup empty. On this trial the five little numbers add to zero, since each book gives the feather to somebody. Now put the feather under Twelve’s cup and do it again. Everything up to Twelve’s first visit is the same. So Twelve’s number is unchanged. Do the same for the other four. Those five numbers, one picked up on each trial, are exactly the change in how many mornings fit.

**Why we need it.** Give them clear glass. Pick a guest and two schedules with the same start up to that guest, where the guest signs immediately in one and waits in the other. We can arrange the promises so that on this guest’s feather trial, changing just their first answer with the feather selects one entire schedule or the other.

Every later choice before the second look can tell which we meant. The signature is present on one path and missing on the other till that guest’s own next chance. There’s just one wrinkle. Midnight can already have signed on the second visit by the time Two gets his second chance. He can remember whether her signature was there on his first. Nobody else needs to choose after that.

The other four feather trials never consult the changed answer. So, if the counts always agree, this guest’s number can’t differ between these two schedules. For schedules with the same first answer, compare both to one with the other answer.

The test also works as a guarantee for restricted views. If it fails you may have to open the blind to see a difference.

<details>
<summary>How big are the families?</summary>

For each guest, in each pile, look at the squares that send the feather to them. If they own some of that pile but leave any out, all their marks in the pile must stay put. Otherwise a constant change would give a negative number of marks or two marks at a square for one guest.

Fix those marks. Fill the remaining squares with whole piles, each going to its guest. That gives every book with the same count in every test, exactly once. To keep [all twenty directions](the-price-of-a-glimpse.md#what-im-buying), check them again on each filling.

Book 1 has 52 fixed squares and ten fillings, seven of them keeping all twenty directions. Those are the odd books in the carriage. Fold’s book on Chalk’s train has 66 fixed squares and just one filling, even before we check the directions.

Among all 33,740,064 books that keep the twenty directions and leave each guest’s own delivery independent of their own signing time, I get **29,624,832 families**.

| Books in a family | Families |
| ---: | ---: |
| 1 | 25,957,856 |
| 2 | 3,446,432 |
| 3 | 95,232 |
| 4 | 31,584 |
| 5 | 90,048 |
| 6 | 640 |
| 7 | 1,792 |
| 8 | 832 |
| 9 | 256 |
| 10 | 128 |
| 14 | 32 |

Here’s the second half of the count. Keep the code in [A Spring Blind](a-spring-blind.md#how-to-look-in-every-book) up to the comment beginning “Sheet numbers” and put this in place of the rest. It packs each set of squares into 72 bits, with the eight possibilities for Twelve, Fourteen and Eight together. It counts each family once for every member, then divides.

~~~cpp
#include <bitset>
#include <map>
using Set = bitset<72>;
using Marks = array<Set,5>;
struct Patch { Set cells; int owner; };
vector<Patch> groups;
Set parts[9][256];
int sizeOf[5]={2,2,2,3,3};
int stepOf[5]={1,2,4,24,8};
Set first[5];
map<int,long long> totals;
void prepare(){
    for(int j=0;j<9;j++) for(int v=0;v<256;v++) parts[j][v]=Set(v)<<(8*j);
    vector<Set> cells(1);
    cells[0].set();
    for(int k:{3,4,0,1,2}){
        for(int j=0;j<72;j++) if(j/stepOf[k]%sizeOf[k]==0) first[k].set(j);
        vector<Set> halves;
        for(auto v:cells){
            groups.push_back({v,k});
            halves.push_back(v&first[k]);halves.push_back(v&~first[k]);
        }
        cells=halves;
    }
}
bool allDirections(const Marks& a){
    for(int k=0;k<5;k++) for(int i=0;i<5;i++) if(k!=i)
        for(int l=0;l<sizeOf[i];l++) for(int h=0;h<l;h++){
            auto u=(a[k]>>(stepOf[i]*l))&first[i];
            auto v=(a[k]>>(stepOf[i]*h))&first[i];
            if(u==v)return false;
        }
    return true;
}
void countFamily(const Book& b){
    Marks a{};
    for(int j=0;j<9;j++) for(int k=0;k<5;k++) a[k]|=parts[j][b[j/3][j%3][k]];
    Set fixed;
    for(auto& p:groups){
        auto owned=p.cells&a[p.owner];
        if(owned!=p.cells) fixed|=owned;
    }
    if(fixed.all()){totals[1]++;return;}
    for(auto& x:a)x&=fixed;
    array<Patch,31> allowed;
    int n=0,found=0;
    for(auto& p:groups)if((p.cells&fixed).none())allowed[n++]=p;
    auto fill=[&](auto& self,Set left)->void{
        if(left.none()){
            if(allDirections(a)) found++;
            return;
        }
        int j=0;
        while(!left[j])j++;
        for(int l=0;l<n;l++){
            auto& p=allowed[l];
            if(!p.cells[j]||(p.cells&left)!=p.cells) continue;
            a[p.owner]|=p.cells;
            self(self,left^p.cells);
            a[p.owner]^=p.cells;
        }
    };
    fill(fill,~fixed);
    assert(found);
    totals[found]++;
}
int main(){
    prepare();
    books(countFamily);
    long long classes=0;
    for(auto [size,n]:totals){
        assert(n%size==0);
        cout<<size<<" "<<n/size<<"\n";
        classes+=n/size;
    }
    cout<<classes<<" families\n";
}
~~~

</details>

## With the blind left on

The post office does a second test for the actual blind you’ve made. Give every possible question a fair yes or no. Do this once for **both** books. Let L be the number of fitting cups in the first book less the number in the second.

Write the [list of necessary answers](a-spring-blind.md#a-check-on-any-one-book) for each square. Give the first book’s lists a plus sign and the second’s a minus. Cross off identical squares. L is the signed sum of the lists that come true.

Square it. For every ordered pair of lists, including a list with itself, multiply the signs. If they disagree on any question pay nothing. Otherwise count the q distinct questions they need between them. Pay the signed amount 1/2ᵠ.

That sum is the average of L². If it vanishes we can’t possibly change the count. Otherwise we can keep fixing one answer at a time on a side with positive sum till we’ve got an example.

Of the 91 pairs from the fourteen books, 49 can give different counts with the glass clear. The same 49 can do it through Chalk’s six little windows. For each of the 49 the average of L² comes to 11/32 with clear glass and 29/128 with Chalk’s windows.

## The fare for forwarding a letter

Pick a particular starting cup, any one. Keep filling the answer cards by coin tosses. What’s the chance of the feather going somewhere different when you change books?

Just add the prices of the squares where the books differ. A square costs 1/32 if both Midnight and Two have signed by the first look, 1/64 if one has, 1/128 otherwise. Those are the chances of making that journey starting from the given cup. It takes the same number of answers to get there whatever you can read.

**Changing the blind can’t alter that fare.** It costs 1/4 from Book 1 to Book 3, and 7/32 from Book 1 to Book 2.

It makes quite a difference what one asks the swallow to count.

·

I’ve laid another place.

If you see Fourteen, tell her the butter’s on her side.

Little pip
