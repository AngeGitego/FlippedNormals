 Documentation of My Process
1. Project Setup
I began by creating a new Unity 3D project using the Universal Render Pipeline (URP) template.
 URP was necessary because it provides access to Shader Graph, which allows visual shader creation without writing HLSL code manually.
 After creating the project, I ensured the URP Asset was assigned in Project Settings → Graphics so all shaders would render correctly.

2. Scene Preparation
I created a new Sphere in the Hierarchy and increased its Scale (e.g., 20x20x20) so the camera could be placed inside it.
 Then, I positioned the Main Camera at the center of the sphere (0,0,0) and adjusted its Near Clipping Plane to a small value (0.01) to prevent clipping through the surface.
 This setup made it possible to view the inner surface of the sphere where the flipped normals would be visible.

3. Shader Graph Creation
Next, I created a new Shader Graph:
Right-click → Create → Shader → Universal Render Pipeline → Lit Shader Graph.
I named it FlippedNormalsShader and opened it in the Shader Graph editor.
Inside the graph:
I added a Normal Vector node (set to World Space).


To invert the normals, I added a Multiply node and multiplied the Normal Vector by -1.
 This effectively flipped the direction of the normals, allowing Unity to render the backfaces instead of the usual outward-facing normals.


I then added a Texture2D property named PanoramaTexture and connected it to a Sample Texture 2D node.
 The RGB output of this node was connected to the Base Color input of the Master Node.
 I exposed the PanoramaTexture property so it could be changed easily in the Material Inspector.


After completing the graph, I saved the shader and closed the Shader Graph editor.

4. Material Setup and Texture Application
I created a new Material and assigned the newly created Shader Graph (FlippedNormalsShader) to it.
 Because the texture property was exposed, a slot appeared in the Material Inspector where I added a 360° panoramic texture.
 This texture wrapped around the inside of the sphere, creating the illusion of being inside an environment.

5. Applying and Testing
I applied the material to the sphere and entered Play Mode.
 From the camera’s perspective inside the sphere, the effect was visible — the inner surface of the sphere displayed the panorama, effectively simulating an immersive 360° environment.
 I experimented with lighting and smoothness values in the material to achieve better realism and depth.

6. Reflection
The shader successfully simulated flipped normals by visually inverting the normal vectors and rendering backfaces.
 This method is efficient because it doesn’t require modifying the actual geometry of the mesh — it’s done purely at the shader level.
However, there are limitations:
The lighting response can appear incorrect if the normals are inverted purely through shading, since lighting calculations may still assume outward-facing normals.


True mesh manipulation (inverting the mesh itself) would produce more accurate physical lighting results.


For immersive 360° effects, Shader Graph’s approach is ideal for visuals but not for physically-based interactions like collisions or reflections.



7. Conclusion
Through Shader Graph and the Universal Render Pipeline, I created a visually convincing flipped normals shader that allows the viewer to experience a 360° panorama from inside a sphere.
 The process demonstrated the flexibility of shader-based effects for achieving creative rendering solutions in Unity.

