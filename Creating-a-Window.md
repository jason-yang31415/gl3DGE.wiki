Note: Much of this article is going to be very similar to the official LWJGL3 start guide, which you can find here: [https://www.lwjgl.org/guide](https://www.lwjgl.org/guide)


***


Create a new class.

In this new class, we need to create a couple new global variables:

	Window window;
	Screen screen;
	
	int WIDTH, HEIGHT;

In the main method, we have to create a new instance of this new class in order to avoid a whole bunch of problems with static and non-static methods. So:

	public static void main(String[] args){
		new MyNewGame().start();
	}

We now have to create a new method called `start()`, containing all of the necessary code to initialize the display.

	public void start(){
		try {
			WIDTH = 960;
			HEIGHT = 540;
			window = new Window(WIDTH, HEIGHT, "My New Game", true, 3, 2);
			window.setErrorCallback(GLFWErrorCallback.createPrint(System.err));
			window.setKeyCallback(new GLFWKeyCallback(){

				@Override
				public void invoke(long window, int key, int scancode, int action, int mods) {
					// TODO Auto-generated method stub
					
				}
				
			});
			
			loop();
			
			// release window and key callback
			window.destroyWindow();
			window.releaseCallbacks();
		} finally {
			// terminate glfw
			glfwTerminate();
			// release error callback
			window.releaseErrorCallback();
		}
	}

First, in this `start()` method, we set that `window` variable that we created to a new `Window` object. The constructor for `Window` takes 5 arguments. The first two are the width and height of the window to be created, in pixels. The next one, a `String`, is the title of the window, shown in the titlebar. The next parameter specifies whether the window should be resizable. The last two arguments, integers, are the major and minor version of OpenGL to be used, where 3 and 2 means OpenGL version 3.2, and 4 and 0 means OpenGL version 4.0, etc. So, `new Window(960, 540, "My New Game", true, 3, 2)` creates a new resizable window 960 pixels by 540 pixels, with "My New Game" in the titlebar, with OpenGL version 3.2.

Next, we set the error callback for the window. This basically specifies where the OpenGL errors should be outputted. `window.setErrorCallback(Callbacks.errorCallbackPrint(System.err))` sets the error to be printed in the Java error output, System.err.

We then set the key callback for the window. Currently, this does nothing because we didn't put anything in the `invoke()` method. This will be covered in a later tutorial dealing with input.

Next, we call a method called `loop()`, which we haven't created yet. This will contain all of the code running during the game.

Finally, we have to clean up some stuff before closing the window. `window.destroyWindow()` obviously destroys the window. `window.releaseKeyCallback()` releases the key callback, and `window.releaseErrorCallback()` releases the error callback. `glfwTerminate()` terminates glfw, which is the windowing library in LWJGL.

Now, we have to create that `loop()` method.

	public void loop(){
		GL.createCapabilities();
		screen = new MainScreen(WIDTH, HEIGHT, window);
		
		// initialize game data here (e.g. create camera, lights, game objects, etc.)
				
		while(!window.shouldClose()){
			screen.loop();
		}
	}

First, `GL.createCapabilities()` creates the OpenGL context. This is vitally important for anything to work.

After this line is where all of the game data, like cameras and lighting, should be initialized. Because we are working on making a blank screen right now, we have no game data to initialize, so this section is left blank.

Next, we have a while loop, which runs while `window.shouldClose()` returns false. Basically, `window.shouldClose()` returns whether or not the window should be closed, like if the X button at the corner of the window has been clicked. 

Now, we create a new `Screen`. Of course, this will give an error, but that's because we haven't created the `MainScreen` class in a second. A Screen is basically a setup in the program. For our basic program, we will only have one screen, but in a complex game, there would be a game screen, a menu screen, a settings screen, etc.

Calling `screen.loop` calls the loop function in the screen, which will handle all of the drawing stuff.

Now to create the `MainScreen`. First, of course we must create a new class.

	public class MainScreen extends Screen {
		
	}

`MainScreen` must inherit `Screen` in order for the program to work. Now, we must fill in the required methods.

The constructor:

	public MainScreen(int WIDTH, int HEIGHT, Window window) {
		super(WIDTH, HEIGHT, window);
	}

Required methods:

	@Override
	public void init(){
		// set up the scene
	}

	@Override
	public void loop() {
		super.loop();

		// draw things

		window.swapBuffers();
		window.pollEvents();
	}

The `init()` method will be where we initialize all of our scene data, from lights to the camera to the actual 3D objects. In loop, which we called from the main class earlier, things will be drawn onscreen. `window.swapBuffers()` functions to actually display the things rendered onto the screen, while `window.pollEvents()` is important for input handling (more in a later tutorial).

Now, everything is done. Running this class will display a blank screen that does absolutely nothing!


***

[Next: Setting Up the Scene](https://github.com/jason-yang31415/gl3DGE/wiki/Setting-Up-the-Scene)