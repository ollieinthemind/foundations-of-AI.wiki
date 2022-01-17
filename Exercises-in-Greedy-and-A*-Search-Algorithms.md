Air Intelligence has recently discovered that using a heuristic to guide flight search can improve capacity of the flight search system. In this assignment, you will implement Greedy and A* searches to traverse the airline map starting from Los Angeles and ending at New York City.
Recently, Air Intelligence has been affected by a recession and some flights had to be discontinued. The map of current Air Intelligence flights is provided below. Notice that the discontinued flights have been deleted from the map. Each of the remaining flights is still labeled by two numbers which are the air fare of the flight in dollars, and the distance between the two airports in miles. Each flight is offered both ways. The table summarizes all the flights and fare and distance values.

![](https://user-images.githubusercontent.com/97854213/149821886-9a74ea52-19e9-4349-8415-e4c2230a453b.png)

Map with price and distance

![](https://user-images.githubusercontent.com/97854213/149821907-d3ca6689-8db3-4919-92e0-b6604e6679b4.png)

The exercise is to implement the following algorithms:
1. Greedy search
a. Using Euclidean distance for the heuristic
b. Using Air Intelligence CEO’s heuristic
2. A* search
a. Using map distance as cost and Euclidean distance for the heuristic
b. Using air fare as cost and Air Intelligence CEO’s heuristic

The following table contains the Euclidean distance from each city to New York.

![](https://user-images.githubusercontent.com/97854213/149821976-45d3ecdb-f44f-4565-a89a-ba41063ead8d.png)

For air fare, the CEO of Air Intelligence has come up with an admissible heuristic to estimate air fare from each city to New York. All the heuristic values are provided in the following table.

![](https://user-images.githubusercontent.com/97854213/149822132-95c41dba-07ab-404c-9876-90945ed8c04c.png)

Output: For each combination of search and heuristic (there are 4 in total as described above), you program will print the following information.
 1st Line: List the names of the cities (separated by commas) in the order traversed by the search. Each city is printed only once on the city’s first visit (precisely when the corresponding node is expanded and not when it is revisited due to backtracking). The search should stop at New York, which is the last node to be printed.
 2nd Line: Output the number of nodes expanded by the search, including New York.
 3rd Line: Output the total traveling distance from Los Angeles to New York
 4th Line: Output the total air fare from Los Angeles to New York


Questions: 
1) What are the advantages and disadvantages of each search algorithm (Greedy and A*)? Draw examples from the output of your program.
2) How would you modify each heuristic to improve the performance of Greedy and A* searches either in terms of the number of nodes expanded or in terms of the optimality of the solution? Discuss the effect of your modified heuristics and the trade-offs.



SOLN:

First the code starts out by including some libraries, then defining two structures that I use, the neighbor and the City. The neighbor contains the name, distance from a parent, and the fare. The city class I used utilized accumulated distances and fares to associate with each city so that they could be stored effectively for the A* search. It will also allow storage of the proper heuristics to use within the search. The city class contains members for both a city with an empty name, (when queues are empty) and for a string when we have a name of a city. There is also an AddNeighbor function that essentially ties a neighbor to a city as well as its parameters. I prototype the two functions before the main program. Which runs BuildMap, then the search which does the task of moving along the path and printing out information. The BuildMap function uses the City Class and the AddNeighbor function to hardcode the map from the assignment and link all the cities together correctly. Once it creates a city, it just pushes it to the back of the city structure until the list is complete. Another tricky thing was to convert a neighbor city to an actual city node, instead of a neighbor node. To do this, there is a function called GetChildCity that just looks at the names of the neighbors and of all the cities and converts a neighbor into a city, so that it has the correct information. 

Finally the search function at line 245. First there is a lot of declaration of variables as it cycles through various city structures when looking through nodes. Some of the variables are unused becuase I was trying to use them differently. The Search Function contains all the necessary code for the Greedy Search and the A* search. The vector and deque methods are essential in utilizing the queueing system. Lines 296 through 309 basically search for the Starting system based off a string provided. Obviously we have Los Angeles so it will find the correct city information for Los Angeles and put that in the frontier. Then it runs the respective code for the search.

1. a. In order to do the greedy search for distance, line 312 should be uncommented to display the label of the respective search. 313, 314, and 315 should be commented out so as not to display the wrong search label. 318 and 319 should be commented so the while loop doesn't use the conditionals of the A* search. Instead 320 should be uncommented. Lines 325 through 386 should all be commented as it corresponds to the A* search. 388 through 470 is the jist of both greedy search codes. Lines 395 through 436, essentially turn the neighbors into actual cities (so as to get heuristic information) and then checks to see if they've been explored.  In order to employ the Euclidian Distance heuristic of the greedy search, lines 448 and 452 must be uncommented and lines 449 and 451 must be commented. These lines are the difference between the Euclidian Distance heuristic rather than then EstimatedPrice hueristic. This if loop looks at all the neighbors' heuristics and chooses the smallest one. It then travels to this city and starts the process over again until the goal is found, storing the accumulated fare, distances, and nodes to be displayed later. Finally, once New York is found, it will display the final values.

1. b.  The estimated price greedy search works with much of the same code as the euclidian distance. The only difference is that lines 448 and 452 will be commented this time, while 449 and 451 will be uncommented. This compares the Estimated Price Heuristic of each city in order to determine the best one to go to. Along with these the label must be different as well. So line 312, 314, and 315 must be commented and 313 should be uncommented. 

2. a. The A* search uses the other section of code to store accumulated distances and fares and compares them. It starts with the search label, so line 314 should be uncommented for the A* Distance search. While 312, 313, and 315 should be commented. In order to use Distance as the conditional heuristic for the search, line 318 should be uncommented while 319 and 320 should be commented. Line 322 should be commented as it pertains to the greedy search. Lines 325 through 386 are the main section of the A* search. Line 388 and on should be commented out because it's the greedy search. Within the A* search code, line 334 should be uncommented while 335 should be commented. These two lines check all cities on the frontier to see if there is a more optimal path to be taken. Once it finds a certain optimal path, it goes to that city and expands it's neighbors, adding them to the frontier, while printing the name of the current city so that the display shows all expanded cities. Until a goal is found OR until all the options have been exhausted, the search continues. So line 349 must be uncommented while 350 is commented. This if loop and the following while loop expands the neighbors and adds them to the frontier based on the desired heuristic. If the goal is found then it lists out all the relavent information.  

2. b. Uses much of the same code as the A* for Distance. The differences are in the conditional checks for optimal paths. Starting from the beginning, 315 should be uncommented, while 312 through 314 should be commented. Line 319 should be uncommented, while 318 and 320 should be commented. This checks the Fare as the heuristic. Again there is much of the same code, except 334 should be commented while 335 should be uncommented. This conditional checks all cities on the frontier for the optimal path (based on A*). Then line 349 must be commented and 350 should be uncommented to check for optimal solutions to the goal. Once the goal has found with optimal solutions checked, it will display the final path information. (If you want to see the process for the path search, then you can uncomment 367 and 368 to see all paths in the search to the goal. Essentially this is how the node number is attained)

