[OpenDUNE's coding style](https://github.com/OpenDUNE/OpenDUNE/wiki/Coding-Style) is very strict. For anyone ever worked in Open Source will very soon notice it is much stricter than many other projects. So why?

The reason is simple: maintainability. Often, developers of projects move on. Leaving behind code that they understand, but nobody else. They will claim: IT IS CLEAR, but others go: wuth .... is written here?

To avoid that problem, we have taken the very strict coding style of OpenTTD, and applied it on OpenDUNE. Many things, in regards of coding style, are talked over, looked at, and decided about.

There is one essential thing you have to know about any coding style: it doesn't matter which you pick, as long as you pick one, and stick to it. Everyone. Always.

The other very important thing: it has to be as unambiguous as possible. Presenting, OpenDUNE's coding style. As Leader Developer I strongly believe we got really far in making a solid coding style, but of course improvements are always possible.

One thing that is often debated about, and that is hard to put down in a list of coding style, is that the code should be explicit, not implicit. This doesn't always make sense to people, even more the hardcore programmers among us. The basic idea is the same here: by having explicit code, you make it easier for others (even more those who are not that known in the C language) to read and understand.

We have many statements which can be removed as they are "implied by the language". But in result, by having them, you don't wonder while reading: didn't they forget NNN. Or: what is this really doing here?

Some examples:

* Our variables are mostly very explicit. There are a few exceptions (Unit *u, Structure *s, int i), but many are full written names. Same goes for function names. Of course we could have named it: MapIV, to mean: Map_IsValid. But .. that is just being lazy. And that is a very big problem for many software out there: because the original author was lazy, you end up with names that you cannot make out. Don't be like that, and use those extra letters; it doesn't hurt anyway, and gives great benefits on the long run.

* Cases in a switch are always ending with either break, return or /* FALL THROUGH */. They always have default statements, even empty ones. Why? You will never wonder: did they forget the default statement, or is it intended? Did they mean the lack of break? You have no idea how many problems got solved because of this strict approach before they caused the problem in the first place. After a commit someone will notice the lack of a break, and will say: I don't see any of the 3 above statements .. fix it. It is based on the idea that humans make mistakes (news-flash, we all do). By having clear defined rules, we allow others to spot mistakes, and stop them from becoming horrible.

* Implied boolean statements. Examples:
````
    char *s = null;
    if (s) {}
````
Or:
````
    int a = 1;
    if (a) {}
````
Or worse:
````
    return !!a;
````
These statements are a pain in the ass if you want to validate what is written. And often lead to errors and problems in the long run. They should be:
````
    if (s != null) {}
    if (a != 0) {}
    return a == 0 ? false : true;
````
Every half-decent coder will go: BUT THEY ARE THE SAME. Yes. They are. Not the first set of code I cannot give to a slight-less-good-half-decent coder, as they will not understand it. The last set, I can give to almost anyone who understand the basics of coding. They will understand what is going on.



All in all, by being explicit we avoid many mistakes, we can spot errors easier, and we create code that is easier to read. It increases productivity. In return, all we have to give is a bit of time writing those letters. So the bottom line there is: only lazy people are not being explicit. OpenDUNE is explicit. Deal with it ;)