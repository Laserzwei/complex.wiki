This is where you compose your complex. I will use our previous Steel Factory from [[Start your first Complex]] and add a Wire Manufacturer to further explain this UI. I used a custom station model to make them mucheasier to integrate into a complex.
![](https://imgur.com/JNjUwqh.jpg)
All Factories so far haven been added using The [X+] Button at top. Imagine the complex as a Grid and you'll realise that from our viewpoint (green Wire Manufacturer) the "Blocks" behind (in X- direction) are occupied. This is where the bottom six Button come to play. They change the viewport and position in the complexGrid. To add a Plastic Manufactuerer on the other end I first click the bottm [X-] Button until the top [X+] activates.
![](https://imgur.com/F5J5IBr.jpg)

After adding a Plastic Manufactuer (Red) with [X-] and an Oil Refinery (Black) with [Z+]. I want to add a Solar Powerplant (blue) next to the Oil Refinery and the Steel Factory (sky Blue). You will see that it does not Locate where you might expect it. That comes from aligning the station to the Complex by using their **Bounding Boxes**.
![started from the Oil Refinery](https://imgur.com/Z8FD4ER.jpg)
started from the Oil Refinery
![Started from the Steel Factory](https://imgur.com/piD90tT.jpg)
Started from the Steel Factory

This is where the advanced build options come in. These 3 sliders that can manually correct the position of stations hava a range of +-100 for x,y,z directions. If they don't reach far enough there are textboxes to further increase/decerease the distance. To integrate the blue Solar Powerplant from the Steel Factory it has to be shifted by 30 units in Z- direction.
![](https://imgur.com/zT8rEbM.jpg)
A look into the [[OverviewTab]] shows us that we are still missing Gold, Coal, Raw Oil and don't have enough scrap metal to satisfy the complexes needs:
![](https://imgur.com/U4HLEzy.jpg)
So let's add some mines and another scrap Metal Trader:
![Gold & Platin Mine (Yellow), Raw Oil Mine(Brown), Coal Mine (Dark Gray)](https://imgur.com/bRIaTuh.jpg)
This concludes the construction Tab.