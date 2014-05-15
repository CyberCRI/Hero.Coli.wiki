### What are linking methods ?

The linking methods are used to bind different components and GameObjects together. It can be done by script, or directly with Unity. The methods are here to establish a convention in the code.


### In a same scene :

* Drag&Drop : if the GameObject needed is inactive, the Drag&Drop through Unity is efficient, and are effective from the beginning of the game.
* `GameObject.Find()` : At first, the link is null. this function permits to find a GameObject in the scene, and also, in the scenes loaded during the game. The GameObject have to be active.
* `GameObject.Find().GetComponent<theComponent>()` : it returns the component asked from the GameObject, as a script or the other Unity components.


`GameObject.Find()` is usefull when it needed to bind components dynamically (the inspector also appears cleaner).


### From different scenes.

The connections **can't** be done by Drag&Drop when the GameObjects are from different scenes.

* LinkManager GameObject : There can be one LinkManager GameObject in each scene. This GameObject have one script, and this script create the links needed from different scenes during the `Start()` of the game.
The script possess already some links by Drag&Drop if the GameObject are inactive, and then, search where those connections are needed. The script find the GameObject from all the scenes loaded by using `GameObject.Find()`.
* During, the game, `GameObject.Find()` can be used anytime in the code, as long as the GameObject is active and present in the scenes loaded.

### Singletons

The singletons are script which have a static method `get()`, that return the unique instance of the script.

### In brief : 

* The Drag&Drop is only used when the GameObject needed is inactive in the scene. 
* The LinkManager ensures that the links between the different scenes, will be create on `Start()`.
* `GameObject.Find()` is more robust than the Drag&Drop, and can be called anytime in the code.