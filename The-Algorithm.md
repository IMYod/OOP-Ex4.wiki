# Algorithm

#### The algorithm based on BFS algorithm, using priority queue. So that the corners of the boxes are the nodes of the graph. Thus we knew to tell the player where he could go, so that for every available lane there was an arch between those nodes.

> Node- green. Edges- red

![image](https://user-images.githubusercontent.com/44750316/50997897-8543c200-152e-11e9-97a7-362dd6bd3662.png)
  
 The progress of the game: 
  
##  Game start:

#### We have determined that the beginning of the game will be where the highest concentration of fruits.
  
![image](https://user-images.githubusercontent.com/44750316/50998123-3185a880-152f-11e9-9528-52289530823f.png)

![image](https://user-images.githubusercontent.com/44750316/50998184-5da12980-152f-11e9-863d-a1354a7e7783.png)
  
## Continue game:
  
#### The player will look for the closest node to him to be able to eat. And once he got to the fruit, he would see if there was any more fruit next to that fruit. This is how the player will continue until the fruit is eaten. Whether he ate them or the pacmans around him!. As we can see "B" is the option that is the best fot the player, despite "A".

![image](https://user-images.githubusercontent.com/44750316/50998548-73631e80-1530-11e9-8d85-ce46f68ca043.png)

#### Additionally, the player will always look to see if there is a ghost threatening him and try to escape to the side or up, if necessary.

![image](https://user-images.githubusercontent.com/44750316/50998758-1f0c6e80-1531-11e9-992e-901a5f37c3c9.png)


### In conclusion, the automated system we built will perform all the analyzes needed for the player, in order to reach all the fruits safely and quickly. 

Hope you Enjoyed!
Elad and yoav.

![image](https://user-images.githubusercontent.com/44750316/50999548-16b53300-1533-11e9-8eae-fea964fac3ff.png)