# Editor
## Static class that contains method to interact with UnityEditor
**Note:** methods of the class are available only if tests are executed in UnityEditor

### Methods:
* `public static void StartPlayMode()` => Starts PlayMode in Editor;
* `public static void StopPlayMode()` => Stops PlayMode in Editor;


# Game
## Static class that contains method to interact with Game itself
**Note:** methods of the class are available only if a Game is started. You can't use it in Edit Mode of the Editor

### Methods:
* _public static void MakeScreenshot(string fileName, string folderName)_ => Make screenshot of a game and save it to Directory.GetCurrentDirectory() + folderName with name fileName.png. If folderName is not exist, than will create it;
* _public static void MakeScreenshot(string fullPath)_ => Make screenshot if a game and save it to path that declared. fullPath argument should contant full path + name of the screenshot with resolution (like *.png). The method won't create folder if it isn't exist, so you should create by yourself;


# GameObject
## Class that contains method to interact with a GameObject
**Note:** use this class to interact with some GameObject of the application

### Methods:
* `public GameObject FindByUPath(string upath)` => Sets Upath locator that will be used to find the GameObject and return its instance;
* `public GameObject FindByName(string root, string name)` => Sets root element and name of the GameObject that will be used to find the GameObject. Root element should be active in hierarchy, otherwise that element wan't be found. The GameObject is descendant of the root element (not only direct child);
* _public GameObject FindByNameAndParent(string root, string name, string parent)_ => Sets root element, parent element and name of the GameObject. Unity will search for root element (should be active in hierarchy), then will search for parent name (could be active and inactive in hierarchy + parent is descendant) and finally will search for GameObject with given name (could be active and inactive in hierarchy + the gameObject is descendant of parent element);
* _public bool Exists_ => property that returns result if the GameObject is exist in the hierarchy;
* _public bool IsActiveInHierarchy_ => property that returns result if the GameObject is active in the hierarchy. NoSuchGameObjectException may be occurred if the gameObject is not existed. Need to be sure that the element is exist, before check if it is active in hierarchy;
* _public bool IsRendering_ => property that returns result if the GameObject is rendering (gameObject.GetComponent<Renderer>().isVisible). NoSuchGameObjectException may be occurred if the gameObject is not existed;
* _public bool IsOnScreen_ => property that returns result if the GameObject is on the screen (by coordinates) but is not guaranteed that any other gameObject is not overlap the GameObject. NoSuchGameObjectException may be occurred if the gameObject is not existed;
* _public bool IsGraphicClickable_ => property that returns result if the GameObject is clickable, checking Graphically (the gameObject is on the screen and Ui.Graphic.RayCast is hit the element first, so no other UI element is overlap the gameObject). NoSuchGameObjectException may be occurred if the gameObject is not existed;
* _public int Count_ => returns number of GameObjects with given locator, if any gameObject was found, Count would be 0;
* _public void Click()_ => emulates Click on first gameObject that was found by set locator;
* _public void SendKeys(string value)_ => sets value to Input of the GameObject (gameObject.GetComponent<InputField>().text = value) that was found by set locator;
* _void Swipe(Constants.Directions direction)_ => emulate Swipe to selected direction (Up, Down, Left or Right) from center of the gameObject that was found by set locator;
* _string GetComponent(string component)_ => returns json of given component. NoSuchGameObjectException may be occurred if the gameObject is not existed;
* _ScreenCoordinates GetCoordinates()_ => returns 2d coordinates of the gameObject. NoSuchGameObjectException may be occurred if the gameObject is not existed;
* _void Should(Condition condition, int timeoutMs)_ => Checks with set timeout a condition (like Should(Be.ActiveInHierarchy)). Will wait timeoutMs until given conditon is fulfilled or timeoutMs has expired;
* _void Should(Condition condition)_ => calls _void Should(Condition condition, int timeoutMs)_ and uses Configuration.TimeoutMs as set timeoutMs;
* _void ShouldNot(Condition condition, int timeoutMs)_ => Checks with set timeout a condition is not fulfilled (like ShouldNot(Be.ActiveInHierarchy)). Will wait timeoutMs until given conditon is not fulfilled or timeoutMs has expired;
* _void ShouldNot(Condition condition)_ => calls _void ShouldNot(Condition condition, int timeoutMs)_ and uses Configuration.TimeoutMs as set timeoutMs;