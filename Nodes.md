This is a (probably incomplete) list and brief overview of the nodes available to use in node based shaders.

## Shader Nodes

### BeckmannSpecularSN

Calculates the specularity factor (Kspec) using the Beckmann model. The Kspec can then be multiplied by a color to get the specular highlight.

### DiffuseSN

Calculates the diffuse color (Idiff) using the Lambert model.

### FresnelSN

Calculates the reflection coefficient (R) based on the index of refraction (IOR) of the material and the angle between the eye and the normal, using Schlick's approximation.

### LightIntensitySN

Calculates the intensity of light based on the inverse square law as well as the power of the light.

### NormalMapConverterSN

Calculates the normal of a vertex given a normal map in object space.

### PhongSpecularSN

Calculates the specularity factor (Kspec) using the Phong model. The Kspec can then be multiplied by a color to get the specular highlight.

***

## Post-Processing Nodes

### BlurSN

Blurs a given texture using an O(N^2) blur. This blur is extremely inefficient and ugly; use the FastGaussianSN instead.

### DepthSN

Reads a depth texture as well as converting a depth into linear form. This node also represents depth as a grayscale color for debugging purposes.

### DepthOfFieldSN

Calculates the blur radius based on the depth to a pixel and the focus distance.

### FastGaussianSN

Blurs a given texture using a separable Gaussian blur in a single direction. Two passes are required for a complete fast Gaussian blur.

***

## General Nodes

### MathSN

Performs the specified mathematical operation on two values.

### MixSN

Mixes two colors or values based on the specified factor.

### NormalizeSN

Normalizes a vector.

### RGBChannelSN

Gets the value of the specified color channel from a color.

### SamplerSN

Gets the color of a texture given a sampler and texture coordinates.

### SamplerCubeSN

Gets the color of a cubemap given a sampler cube and a vector.

***

## Input Output

### InputSN

Contains input values for various geometry properties.


### OutputSN

Contains the output node for the final fragment color.
