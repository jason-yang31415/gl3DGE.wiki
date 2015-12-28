First, to set up the scene, we obviously have to create a new scene.

Remember that section of the `loop()` method where we initialize the game data? 

Somewhere in the `loop()` method, before the while loop, we have to initialize game data, including the scene. We're now adding stuff there.

	public void loop(){
		GL.createCapabilities();
		
		scene = new Scene();
		scene.setCamera(new Camera());
		scene.setLight(new Light(new Vector3f(0, 0, 0)));
		
		while(!window.shouldClose()){
			// ... other stuff from previous tutorial ...
		}
	}

So here we've added three new lines of code. `scene = new Scene()` creates a new scene. It may be helpful in the future to set `scene` as a global variable in this class.

Next, we create a new camera and set it as the camera for the scene by calling `scene.setCamera(new Camera())`. It's pretty self explanatory.

Now, we create a new light and set it as the light. The constructor for a light has one argument, a Vector3f. A Vector3f is a vector containing 3 floats. In this case, it refers to the coordinates of the light. So, `new Light(new Vector3f(0, 0, 0))` creates a new light at coordinates (0, 0, 0). We set that as the light for the scene with `scene.setLight()`.

We've now created the scene for the game. Although this hasn't actually done anything, it will be important in the future.


***


[Next: Creating a Game Object](https://github.com/jason-yang31415/gl3DGE/wiki/Creating-a-Game-Object)