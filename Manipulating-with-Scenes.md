Every game created with ibQ2D should have at least one scene! You can think of a scene as a wrapper for all `GameListener` objects present in it. A scene itself, therefore, consists of them.
# Adding a scene
Let's have a look at how you can set up your first scene.

Suppose we want to create a scene called `MainScene`, which consists of `Player`, `Enemy` and `HUD` `GameListener` objects.

    public class MainScene extends Scene {
       @Override
          public void initializeScene() {
             AddToScene(new Player());
             AddToScene(new Enemy());
             AddToScene(new HUD());
          }
    }
 So, our `MainScene` class have to extend `Scene` and override `initializeScene()` method. In this method we have to add our `GameListener` objects to the scene using `AddToScene()` method. Note that `AddToScene()` method takes a `GameListener` object as it's parameter.

### Persistent game objects
You can add _persistent_ `GameListener` objects to a scene, meaning that if the scene changes or restarts they will not be destroyed. A good example using this technique will be setting a background music object to be persistent, so that the music won't stop when changing scenes. You do this by calling `AddToScenePersistent()` method when registering `GameListener` object in your scene.

**Note** that the engine ensures that there are no object duplications made when using `AddToScenePersistent()`. **However**, it is recommended to use a <a href="https://en.wikipedia.org/wiki/Singleton_pattern" target="_blank">singleton pattern</a> on persistent objects, so that there are no memory leaks created.
`AddToScenePersistent(AudioSource.getInstance())`

### Registering a scene
To let the engine know that you have created a scene, you need to explicitly add it to `scenes` array in `Application` class:

`public static final Scene scenes[] = new Scene[] { `**`new MainScene()`**` };`

***
# Loading another scene
Now suppose something happens and we want to change our scene to _"SomeOtherScene"_. After creating and adding it to `scenes` array, we can do this using `load()` method in  `SceneManager` class:

`SceneManager.load("SomeOtherScene");`

After this call, **the engine will take care of all `GameListener` objects** in the `MainScene` and load `SomeOtherScene`.

***
# Additive scene loading
Loading a scene additive is just like normal scene loading, except all objects in an additively loaded scene _will NOT_ be destroyed. You can load a scene additive like this:

`SceneManager.loadAdditive("SomeOtherScene");`
 
unloading is similar:

`SceneManager.unloadAdditive("SomeOtherScene");`

Note that simply loading a scene additive doesn't change your current scene, thus, no matter how many additive scenes you have loaded, `Application.loadedScene()` will still return an index of your _not-additive_ loaded scene.