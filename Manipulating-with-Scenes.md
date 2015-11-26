Every game on ibQ2D should have at least one scene! You can think of it as a wrapper for all _GameListener_ objects present in it. A scene itself, therefore, consists of them.

Let's have a look at how you can set it up.

    public class MainScene extends Scene {
       @Override
          public void initializeScene() {
             AddToScene(new Player());
             AddToScene(new Enemy());
             AddToScene(new HUD());
          }
    }
Suppose we want to create a scene called `MainScene`, which consist of `Player`, `Enemy` and `HUD` `GameListener` objects. Our `MainScene` class have to extend `Scene` and override `initializeScene()` method, where we have to add our objects to the scene using `AddToScene()` method. Note that `AddToScene()` method takes a `GameListener` object as it's parameter. 

_You do nothing more then add objects to a scene in your scene class!_

To let the engine know that you have created a scene, you need to explicitly add it to `scenes` array in `Application` class:

`public static final Scene scenes[] = new Scene[] { `**`new MainScene()`**` };`

***

Now suppose something happens and we want to change our scene to _"SomeOtherScene"_. We can do this using `load()` method in  `SceneManager` class:

`SceneManager.load("SomeOtherScene");`

After this call, **ibQ2D will take care of all `GameListener` objects** in the `MainScene` and load `SomeOtherScene`