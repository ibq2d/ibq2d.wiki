**ibQ2D**, like most of the game engines, is an event driven system. It lets you control the flow of your game through the callback methods. They are called _on each_ `GameListener` object present in the _current_ scene.

Here is a detailed description of them.

| method name | description |
| ------------- | ---------- |
| **`awake()`**     | Called only once when the scene is being loaded. The place to do all initialization needed.      |
| **`onEnable()`**  | Called when a `GameListener` object has been _enabled_. |
| **`start()`**     | Called right after `onEnable()` and only if the `GameListener` object is _enabled_!<br> Also, it is important to understand that this method is called only once in the given scene (per `GameListener` object)!|
| **`update()`**    | Called every frame and only if the `GameListener` object is _enabled_! A place to update your game world.    |
| **`draw()`**    | Called every frame and only if the `GameListener` object is _enabled_! A place to draw your objects in the game world.   |
| **`onDisable()`**  | Called when a `GameListener` object has been _disabled_. |
| **`destroy()`**   | Called when a different(/current) scene is about to load(/restart), or when the application is closed by the user. |
| **`onQuit()`** | Called when the user closes the application. |

The following diagram shows a flowchart of these event functions.

![Event Functions Flow Chart](http://s2.postimg.org/lquqz8kft/Event_Func_Flow_Chart_1.png)