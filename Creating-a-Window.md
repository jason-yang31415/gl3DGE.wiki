Note: Much of this article is going to be very similar to the official LWJGL3 start guide, which you can find here: [https://www.lwjgl.org/guide](https://www.lwjgl.org/guide)


***


Create a new class.

In this new class, we need to create a new global variable:

	Window window;

In the main method, we have to create a new instance of this new class in order to avoid a whole bunch of problems with static and non-static methods. So:

	public static void main(String[] args){
		new MyNewGame().start();
	}

We now have to create a new method called `start()`, containing all of the necessary code to initialize the display.

	public void start(){
		try {
			int WIDTH = 960;
			int HEIGHT = 540;
			window = new Window(WIDTH, HEIGHT, "My New Game", true, 3, 2);
			window.setErrorCallback(Callbacks.errorCallbackPrint(System.err));
			window.setKeyCallback(new GLFWKeyCallback(){

				@Override
				public void invoke(long window, int key, int scancode, int action, int mods) {
					// TODO Auto-generated method stub
					
				}
				
			});
			
			loop();
			
			// release window and key callback
			window.destroyWindow();
			window.releaseKeyCallback();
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
		
		// initialize game data here (e.g. create camera, lights, game objects, etc.)
				
		while(!window.shouldClose()){
			glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
			
			// do game stuff here (e.g. updates, draw, etc.)
			
			window.swapBuffers();
			window.pollEvents();
		}
	}

First, `GL.createCapabilities()` creates the OpenGL context. This is vitally important for anything to work.

After this line is where all of the game data, like cameras and lighting, should be initialized. Because we are working on making a blank screen right now, we have no game data to initialize, so this section is left blank.

Next, we have a while loop, which runs while `window.shouldClose()` returns false. Basically, `window.shouldClose()` returns whether or not the window should be closed, like if the X button at the corner of the window has been clicked. 

Inside the while loop, we first need to clear the screen with `glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)`. This just clears the screen. Because we're just showing a blank screen right now, this doesn't actually do that much, but it will be important later (when we actually draw stuff).

After this line, we do all of the updates and draws. Again, we're not drawing anything right now. Moving on.

`window.swapBuffers()` displays everything that is drawn onto the screen. Everything is drawn onto one buffer, the back buffer. In order for it to be shown on the screen, it has to be moved to the front buffer.

`window.pollEvents()` polls for events and is necessary for everything to function properly.

Now, everything is done. Running this class will display a blank screen that does absolutely nothing!


***

[Next: Setting Up the Scene](https://github.com/jason-yang31415/gl3DGE/wiki/Setting-Up-the-Scene)