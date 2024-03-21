# About the eventType parameter

Currently there is only one function, but more will be added in the future.<br>
<br>
## zombiewalk
Customize the walking speed of zombies that appear in events.<br>
<br>
Entry example<br>
**eventType = zombiewalk:10,30,5<br>**
<br>
"zombiewalk"<br>
This is a fixed phrase.<br>
<br>
10,30,5 = Slow walk , Fast walk, running zombies<br>
Determine the percentage of each zombie<br>
<br>
Figures are calculated using weighted averages<br>
For example, if you set it to "0,0,1", all zombies that appear will run.<br>
<br>
30,60,10 … In this case, the percentage of running zombies appearing is 10%<br>
20,20,10... Running zombies will appear at a rate of 20%, and walking and trotting zombies will each appear at a rate of 40%.<br>
<br>
![image](https://github.com/pkszZomboid/pkszTH/assets/161173594/4167a00e-d458-4212-8513-f9c0f1b1509d)
<br><br>
- If "Enable walking speed change" is not checked, the event settings will be ignored and you will revert to the normal sandbox settings speed<br>
- Even if eventType is not set to Zombie Walk, it will revert to the sandbox setting speed.<br>
<br>
Sample of the "zombiewalk" event settings.<br><br>

> -- = <br>
> eventID = runZombies<br>
> eventDescription = Sighting of a running zombie<br>
> eventNote = I want you to come back alive<br>
> eventType = zombiewalk:1,0,3<br>
> eventTimeout = 180<br>
> HordeDensity = 12<br>
> InventoryItem = Base.Bag_ALICEpack<br>
> loadOutSelectCD = horde<br>
> cordListSelectCD = largeRoom,largeplace<br>
> leaderOutfit = Mix<br>

<br>
In this event, 12 zombies will spawn, and there will be three times as many running zombies as walking zombies (so an average of 9).<br>
<br>



