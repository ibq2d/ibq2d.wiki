**ibQ2D**, like most of the game engines, is an event driven. It lets you control the flow of your game through the callback functions. They are called _on each_ `GameListener` object present in the _current_ scene.

Here is a detailed description of them.

| function name | description |
| ------------- | ---------- |
| **`awake()`**     | Called only once when the scene is being loaded. The place to do all initialization needed.      |
| **`onEnable()`**  | Called when a `GameListener` object has been _enabled_. |
| **`start()`**     | Called right after `onEnable()`. It's not called if the `GameListener` object is _disabled_! Also, it is important to understand that it is called only once in the given scene (per `GameListener` object)!|
| **`onDisable()`**  | Called when a `GameListener` object has been _disabled_. |
| **`destroy()`**   | Called when a different_ (/current) _ scene is about to load_ (/restart) _, or when the application is closed by the user. |
| **`onQuit()`** | Called when the user closes the application. |

The following diagram shows a flowchart of these event functions.