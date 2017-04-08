Note: The DefaultGameObjectShader class will no longer be supported, in favor of NodeBasedShader, as described in this article. The original (hopefully still applicable) article on using the default GameObject shader can be found here: [Archive: Creating a Game Object](https://github.com/jason-yang31415/gl3DGE/wiki/Archive:-Creating-a-Game-Object).

Note: This is a WIP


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

Now, we create a `NodeBasedShader`, which writes GLSL for you so you don't have to. We then tell the NBS that we will be using the vertex position (of course), which is supplied by the mesh we created earlier, as well as the vertex color, which is supplied by the material we passed into the mesh.


***


Next: Shaders