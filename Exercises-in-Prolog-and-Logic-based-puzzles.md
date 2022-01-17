The purpose of this exercise is to give you experience in dealing with GNU Prolog/gprolog systems and working with practical systems that support Horn knowledge bases and inference by using unification and modus ponens/backward chaining.
Problem: Six aspiring LA-based actors (Aaron, Arthur, Bradley, Durant, Isaac, and Manuel) are queuing up in a casting line. Each actor has a different manager and lives on a different street. They also have different former jobs and love different kinds of food. The managers are named Ken, Kitty, Mary, Phillip, Rose, and Taylor. Three of them are male (Ken, Phillip, Taylor) and three of them are female (Kitty, Mary, Rose).

1. Isaac lives on Santa Monica blvd and has a manager named Kitty.
2. Aaron is managed by Phillip, likes to eat Hot Dog and stands in front of (in the line) the actor whose manager is Taylor.
3. Durant used to be a writer and lives on Hollywood blvd.
4. Ken is a manager of the actor that lives on Sunset blvd.
5. The actor that Taylor manages used to be a psychologist.
6. Arthur used to be a salesman and has a male manager.
7. The actor who has Rose as his manager loves to eat Hamburger, but he has never been in the navy nor has he been a historian.
8. Bradley used to be a soccer player and he likes to eat Kebab.
9. Manuel stands next to Aaron (either in front of or behind). He also stands next to the actor who likes to eat Tacos.
10. The actor who likes to eat Tacos used to be in the navy.
11. The actor who used to be a psychologist is behind (in the line) the actor who lives on Beverly blvd.
12. Arthur likes to eat Bento.
13. The actor who lives on Melrose ave is at the back of the line.
14. The actor who likes to eat Pasta lives on Wilshire blvd and has a male manager.
15. The actor who likes to eat Hamburger stands behind the actor who lives on Sunset blvd.



Questions:
a) According to Prolog, how many solutions are consistent with the rules?
b) If we take out clue #9, who could possibly be the third person in the line?
c) Submit a second version of your assignment which contains a Prolog solution to the original problem (i.e., question a) with one change: Clue #13: The actor at the back of the line lives either on Melrose or on Santa Monica.

Programming:
1. Please construct a prolog file actors.pl to represent the knowledge base in questions a) and b). Construct another prolog file actors2.pl to represent the knowledge base in question c).
2. Please use GNU prolog or gprolog to solve the above riddle and to find the answers to the questions above. Write out your query sentences

1. Within "actors.pl" file there are the first four lines that represent placement predicates for the lists. The next line I made represent the idea that an actor can have a male manager. Essentially, if we say the actor has a male manager, then it is either Ken, Phillip, or Taylor. This can have one subtle problem as it won't check to see if the manager is already in use by a different actor or contradicting list. In order to alleviate this, I simply made a no_dups function that says one manager can not manage two different people and that each list has to have a unique manager. This solves the problem of possibly putting one manager on two lists due to the manager being male. Finally the myprogram(Data) function combines all of the hints to create the possible solutions for the entire list. The hints are in the order as listed in the assignment, the only exception being hint 13 which states that the actor on melrose is at the back of the line. This hint is in the first declaration of the list.

3. For question a, after compiling the actors file (when in gprolog type in "consult(actors)." without the quotes to compile), to see the solutions type "myprogram(Data)." without the quotes. For question a, there are two solutions. 

The first solution is:

Data = [[aaron,phillip,beverly,_,hot_dogs],[manuel,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,navy,tacos],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[bradley,_,melrose,soccer_player,kebabs]]

For the wild cards that are available we can use the process of elimination to determine that aaron was a historian and bradley is managed by mary. 

The second solution is:
Data = [[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[manuel,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,navy,tacos],[bradley,_,melrose,soccer_player,kebabs]]

Here aaron is still the historian and bradley is managed by mary, the order however is different. 




For question b, if we take out clue 9 that says where manuel is standing, then run it in prolog, we can see that the third person could indeed be manuel (obviously) or durant or isaac or arthur or aaron in different solutions. bradley is the only one who cannot be third in line, he is always at the back of the line. The elimination of the rule allows a lot more freedom for the first 5 actors to be positioned. The solutions are:

Data = [[isaac,kitty,santa_monica,_,_],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[bradley,_,melrose,soccer_player,kebabs]] ? a

Data = [[isaac,kitty,santa_monica,_,_],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[arthur,ken,sunset,salesman,bento],[isaac,kitty,santa_monica,_,hamburger],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[durant,rose,hollywood,writer,hamburger],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[arthur,ken,sunset,salesman,bento],[isaac,kitty,santa_monica,_,hamburger],[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,_,_],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[durant,rose,hollywood,writer,hamburger],[arthur,ken,sunset,salesman,bento],[isaac,kitty,santa_monica,_,hamburger],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[isaac,kitty,santa_monica,_,_],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[arthur,ken,sunset,salesman,bento],[isaac,kitty,santa_monica,_,hamburger],[durant,rose,hollywood,writer,hamburger],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[durant,rose,hollywood,writer,hamburger],[arthur,ken,sunset,salesman,bento],[isaac,kitty,santa_monica,_,hamburger],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[isaac,kitty,santa_monica,_,_],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[arthur,ken,sunset,salesman,bento],[isaac,kitty,santa_monica,_,hamburger],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[_,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,_,_],[bradley,_,melrose,soccer_player,kebabs]]

We can not definitevely get some of the wild cards due to lack of information and so we can't use process of elimination. So there are a few more permutations of the individual solutions. 





Finally, question c asks us to change rule 13 into an either scenario. This is similar to the male manager aspect so I created another predicate that stated if it was true then the actor at the end had to live on either melrose or santa monica. There also had to be a no duplicates function for the streets the same way there couldn't be duplicates for managers. This yields 4 possible solutions:

Data = [[aaron,phillip,beverly,_,hot_dogs],[manuel,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,navy,tacos],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[bradley,_,melrose,soccer_player,kebabs]] ? a

Data = [[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[manuel,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,navy,tacos],[bradley,_,melrose,soccer_player,kebabs]]

Data = [[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[bradley,_,_,soccer_player,kebabs],[aaron,phillip,beverly,_,hot_dogs],[manuel,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,navy,tacos]]

Data = [[bradley,_,_,soccer_player,kebabs],[arthur,ken,sunset,salesman,bento],[durant,rose,hollywood,writer,hamburger],[aaron,phillip,beverly,_,hot_dogs],[manuel,taylor,wilshire,psychologist,pasta],[isaac,kitty,santa_monica,navy,tacos]]

Wild cards can be determined through process of elimination.