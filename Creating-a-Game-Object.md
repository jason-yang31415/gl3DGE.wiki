Since modern OpenGL basically doesn't use immediate mode for rendering anymore, in order to render objects, it is easiest to load them from a file.

To render something, first we have to create an OBJ file and an accompanying material (.mtl) file. Go to a 3D mesh editor, such as Blender, and create whatever you want to render. Then, export to an OBJ file, making sure to write normals and to triangulate faces, as well as exporting the material file.

Now, move the .obj and .mtl files to somewhere in the project directory. It is recommended to create a new folder under `src` to store all of the OBJ and .mtl files. Lets call this new folder `obj`.

Now, the `src` folder should look something like this:

    -src
        -other classes
        -obj
            -myobj.obj
            -myobj.mtl

Something else needed to draw objects in OpenGL is a called a shader. Actually, there are two shaders necessary, a vertex shader and a fragment shader. Writing shaders is complex, so gl3DGE uses a default set of shaders. Download them here: https://github.com/jason-yang31415/gl3DGE/tree/master/src/shaders.

Now we have to store those shaders somewhere in the project directory. Again, it is recommended to create a new folder under `src`, like `shaders`, to store the shaders.

A final file is required. While OBJ files store information about vertices, it does not store all of the data necessary for a game object. It does not contain the location of shaders, textures, and other resources. To solve this, gl3DGE by default reads something called a .mesh file, which stores additional data. So, create another folder under `src`, call it `mesh`. In this, we have to create a new file, for example, `mygameobject.mesh`. Now we open this file in a text editor, like Notepad.

In the file, add:

    vertex: shader.vert
    fragment: shader.frag
    obj: myobj.obj

First, we have to specify the filenames of the vertex and fragment shaders. Then, we specify the filename of the OBJ file. In more complex meshes, additional parameters can be added (described in later tutorials).

Now, the `src` folder should look something like this:

    -src
        -other classes
        -obj
            -myobj.obj
            -myobj.mtl
        -shaders
            shader.vert
            shader.frag
        -mesh
            mymesh.mesh

Now, we have to add this to our code. First, we have to specify in which folder the shaders, OBJ files, and meshes are stored. So, in the `start()` method we wrote in a previous tutorial, we have to add the following lines (before we call `loop()`):

			Resource.setGameObjectDir("/mesh/");
			Resource.setOBJDir("/obj/");
			Resource.setShaderDir("/shaders/");

This tells the game engine where to look for each file.

Remember that section in the previous tutorial where we load all of the game data? Now, we have more game data to load. We have to add the following lines:

		GameObject mymesh;
		try {
			mymesh = GameObject.loadGameObject("mymesh.mesh", new DefaultGameObjectInit());
		} catch (IOException e) {
			// TODO Auto-generated catch block
			e.printStackTrace();
		}

It is recommended to make `mymesh` a global variable, but it is not necessary. Basically, here we load the mesh file we created into a mesh. The `DefaultGameObjectInit()` is a class which loads the information from the mesh file into a `GameObject`. If you are using a custom shader, not the default ones downloaded, then you have to write a new `GameObjectInit`, but most likely the `DefaultGameObjectInit` is sufficient.

Now, we have to draw the object on the screen.

		while(!window.shouldClose()){
			glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
			
			scene.getCamera().update();
			
			mymesh.update(scene);
			mymesh.draw();
			
			window.swapBuffers();
			window.pollEvents();
		}

Here, we've added three lines. `scene.getCamera().update()` first gets the camera that we created in the previous tutorial, then updates it. `mymesh.update(scene)` updates the new mesh we just created with the scene created in the previous tutorial. `mymesh.draw()` draws the mesh.

Running this program now will show the interior of the mesh (most likely), because the camera defaults to (0, 0, 0) and the mesh also is drawn at (0, 0, 0). However, it is easy to move both the camera and the object around, as will be shown in later tutorials.


***


Next: Texturing