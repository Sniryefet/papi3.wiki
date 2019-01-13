# Algorithm planning 
For the game we had to come up with an algorithm to achieve the highest score as possible in a packman like game.
We had to take in to consideration few factors like : 
***
* Eating fruits or packmans will gain you 1 point each.
* Finish eating the fruits before the time is over will gain you 1 point for every second left.
* Avoid Ghosts and Boxes since they decrease your score . 
***
We came up with an idea to make a Graph of the map composed from the packman "Player" , corner of the boxes(Each box add 4 vertices at max to the graph) and a fruits. We ran the well known "Dijkstra" calculating the distances for the fruits the  algorithm Then taking the route for the closest fruit to you.
***
Each time we start our algorithm after getting the player to his destination and by that we find out the next destination it needs to reach. After getting its next destination we forward the player towards it.
***
### Algorithm diagram:
![](https://github.com/Sniryefet/papi3/blob/master/Pictures/algo%20diagram.png)
***
### While running footage:
![](https://github.com/Sniryefet/papi3/blob/master/Pictures/ingame%20footage.jpg)