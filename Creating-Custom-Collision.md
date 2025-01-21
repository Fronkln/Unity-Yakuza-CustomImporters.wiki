# **Step By Step**
1) Put the SCT/GCT into Unity, it will be imported automatically<br>
2) Place it into the scene<br>
3) Add "GCT Export Data Custom" component to any meshes you want. This could be as simple as a basic cube or an entire mesh of a map. You don't have to touch most settings other than "Material Type"<br>
4) Make sure the meshes you want to generate a collision for is a child of the imported GCT<br>
5) Click on the GCT object, adjust export path and press export<br>
6) Enjoy<br><br>
**Protip: You can place the GMD on the scene as well to make collision editing much easier**<br>
![](https://github.com/Fronkln/Unity-Yakuza-CustomImporters/blob/main/coll_tutorial1.PNG)<br>
![](https://github.com/Fronkln/Unity-Yakuza-CustomImporters/blob/main/coll_tutorial1.PNG)<br>
![](https://github.com/Fronkln/Unity-Yakuza-CustomImporters/blob/main/coll_tutorial2.PNG)<br>
![](https://github.com/Fronkln/Unity-Yakuza-CustomImporters/blob/main/coll_tutorial3.PNG)<br>
![](https://github.com/Fronkln/Unity-Yakuza-CustomImporters/blob/main/coll_tutorial4.PNG)<br>
![](https://github.com/Fronkln/Unity-Yakuza-CustomImporters/blob/main/coll_tutorial5.PNG)<br>
<br><br>
# Video Tutorial Of Generating Custom Collision From Mesh<br>
[Video](https://www.youtube.com/watch?v=Nmh3CVkAb_k)<br><br><br><br>
### Work in progress page. Some IMPORTANT notes:

1. X Scale of the imported GCT must be made negative for OOE/OE (-1, 1, 1) and positive for DE (1,1,1)
2. Collisions wont work beyond the extents of the map/node AABox (super important pitfall)
3. Don't delete the first shape in a SCT. It usually holds important Node AABox data, just move it to a place the player cant reach
4. Change SCT bounds to 9999, 9999, 999 and the first shape's Node AABox extents to 9999, 9999, 9999 to fix issues related to going out of collision bounds
