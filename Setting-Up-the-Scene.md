First, to set up the scene, we obviously have to create a new scene.

Remember that `init()` method  in `MainScreen` where we initialize the game data? 

First, create a global scene variable in `MainScreen`.

	Scene scene;

We're now going to initialize the scene here.

	@Override
	public void init(){
		scene = new Scene();
		scene.setCamera(new Camera());
		scene.addLight(new Light(new Vector3f(0, 0, 0)));
	}

So here we've added three new lines of code. `scene = new Scene()` creates a new scene.

Next, we create a new camera and set it as the camera for the scene by calling `scene.setCamera(new Camera())`. It's pretty self explanatory.

Now, we create a new light and set it as the light. The constructor for a light has one argument, a Vector3f. A Vector3f is a vector containing 3 floats. In this case, it refers to the coordinates of the light. So, `new Light(new Vector3f(0, 0, 0))` creates a new light at coordinates (0, 0, 0). We add that light to the scene with `scene.addLight()`.

We've now created the scene for the game. Although this hasn't actually done anything, it will be important in the future.


***


[Next: Creating an Object](https://github.com/jason-yang31415/gl3DGE/wiki/Creating-an-Object)