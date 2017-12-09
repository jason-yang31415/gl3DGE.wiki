Note: The DefaultGameObjectShader class will no longer be supported, in favor of NodeBasedShader, as described in this article. The original (hopefully still applicable) article on using the default GameObject shader can be found here: [Archive: Creating a Game Object](https://github.com/jason-yang31415/gl3DGE/wiki/Archive:-Creating-a-Game-Object).


***


In this article, we will create a square to display on-screen.

First, create a global variable for the object we're creating.

	GameObject square;

Now, where we're setting up the scene (i.e. in `init`):

	Material mat = new Material();
	mat.setDiffuse(new Vector3f(1, 1, 1));
	Mesh mesh = MeshFactory.createSquare(mat);

Here, we create a new `Material` with a diffuse color of white, and create a square mesh with this material. 

	NodeBasedShader nbs = new NodeBasedShader();
	nbs.addInput(ShaderNodeValue.INPUT_POSITION, nbs.getInputNode().getOutPosition());
	nbs.addInput(ShaderNodeValue.INPUT_COLOR, nbs.getInputNode().getOutColor());
		
	nbs.getOutputNode().setInColor(nbs.getInputNode().getOutColor());

Now, we create a `NodeBasedShader`, which writes GLSL for you so you don't have to. We then tell the NBS that we will be using the vertex position (of course), which is supplied by the mesh we created earlier, as well as the vertex color, which is supplied by the material we passed into the mesh.

We then set the output color of the shader to be the input color that we provide (which is white in this case, since the diffuse color is white).

	try {
		nbs.loadShaders();
	} catch (IOException e) {
		e.printStackTrace();
	}
		
	nbs.check();
	nbs.init();

This compiles the shader and makes sure that everything is in order before proceeding.

	VertexDataObject vdo = new VertexDataObject();
	vdo.loadVertexData(mesh, nbs);
	square = new GameObject(nbs, vdo);

Now, we create a `VertexDataObject`, which will store the various buffer objects, such as Vertex Buffer Objects, Element/Index Buffer Objects, etc... (don't worry about it). You can think about like this: a `Mesh` is a template for a 3D object, while a `VertexDataObject` is the actual usable form. The `VeretxDataObject` contains more low level data structures, like FloatBuffers rather than the highly object-oriented and easy-to-understand structure of the `Mesh` class. `Mesh` is essentially the template for `VertexDataObject`.

Anyway, we load the `mesh` and the `nbs` into the `vdo`, which is the first time the mesh and the shader are linked together. Then, we create a `GameObject` using the `nbs` and `vdo`.

	Matrix4f projection = Matrix4f.perspective(90, 16/9f, 0.01f, 10);
	nbs.setMVP(new Matrix4f(), new Matrix4f(), projection);

We must also set the model, view, and projection matrices (this one especially) of the new square. The projection matrix contains the information necessary to "project" the square from 3D space into 2D screen space. Here, we're using a perspective projection, which is what you'll most likely need for a first person game, for example. The square is now ready to be drawn.

One thing though...the mesh will initialize centered on the coordinates (0, 0, 0). The camera we created will also initialize on these coordinates. Because they are in the same location, nothing will show up on screen if we just draw it like this. So:

	square.translate(0, 0, 1);

We move the square forward (positive Z axis) into the view of the camera. (We will discuss transformations in depth in a later tutorial). Now the square, when drawn, will actually show up.

Next, we have to actually draw it. In the `loop()` method, add the following:

	square.update(scene);
	square.draw();

This will update and draw the square on screen.


***


Next: Shaders