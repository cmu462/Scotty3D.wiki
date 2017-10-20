Welcome! PathTracer is Scotty3D's realistic, globally illuminated renderer, capable of creating images of complex scenes using path tracing.

[[media/dragon_example.png|width=600px]]

PathTracer is run with the following basic syntax

```
./scotty3d ../media/pathtracer/basic/sphere_diffuse.dae
```

The following are Pathtracer command line options:

| Option     | Description                              |
| ---------- | ---------------------------------------- |
| `-t <INT>` | Number of threads used for rendering (default=1) |
| `-s <INT>` | Set the number of camera rays per pixel (default=1) (should be a power of two) |
| `-l <INT>` | Number of samples to integrate light from area light sources (default=1, higher numbers decrease noise but increase rendering time) |
| `-m <INT>` | Maximum ray "depth" (the number of bounces on a ray path before the path is terminated) |
| `-h`       | Print command line help                  |

Note that when PathTracer exists alongside MeshEdit in Scotty3D! Everything in MeshEdit continues to be available, and we will now use an additional set of commands to interact with PathTracer.