## SOP Nodes
For more information regarding any of the following nodes, please reference the built-in help cards. 

* `gaussian_splats_align_by_points`: Align a Gaussian splat model to the world origin. _Now supports SH rotation._
* `gaussian_splats_attribute_adjust`: Quickly modify and preview Gaussian splat attributes, including spherical harmonics.
* `gaussian_splats_bake`: Bake Gaussian splats to points, mesh, and density volumes. Great for voxelizing splats, converting to coloured meshes, and simulating volumes.
* `gaussian_splats_convert`: Convert between GSOPs and Houdini's native splat conventions (attributes).
* `gaussian_splats_crop`: Crop or group a splat model.
* `gaussian_splats_dbscan`: Density-based spatial clustering useful for removing noise and outliers.
* `gaussian_splats_deform`: Deform splat models using polygonal geometry (e.g., using meshes created with GSOPs Coarse Meshing Utilities). _Now supports per-point scale and SH rotation._
* `gaussian_splats_export`: Export Houdini Gaussian splat geometry to disk, converting all relevant point data to native Gaussian splat attributes in the process. _Updated to support SH refactor._
* `gaussian_splats_feature_analysis`: Perform statistical analysis of Gaussian splat models.
* `gaussian_splats_from_polygons`: Create Gaussian splats (without training) from surfaces or volumes for splat infill and other creative effects.
* `gaussian_splats_generate_training_data`: Generate synthetic data suitable for training clean Gaussian splat models. _Now supports rendering with Karma and other 3rd party renderers._ 
* `gaussian_splats_hald_clut`: Apply color adjustment to splats based on [Hald Color Look-Up Tables](https://www.quelsolaar.com/technology/clut.html).
* `gaussian_splats_histogram`: Plot and edit splats in histogram space based on any floating point attribute (great for targeted adjustments and cleanup).
* `gaussian_splats_import`: Load a trained Gaussian splat model, converting all relevant data to native Houdini point attributes. _Updated to support SH refactor and downstream edits._
* `gaussian_splats_import_cameras`: Import a cameras.json file generated as a result of training Gaussian splat models (via Inria's implementation).
* `gaussian_splats_mirror`: Mirror Gaussian splats while preserving view-dependent effects (spherical harmonics).
* `gaussian_splats_reduce`: Developed by [Bailey Tsang](https://www.linkedin.com/in/baileytsang/) and [Eyeline](https://eyelinestudios.com/), this [NanoGS](https://saliteta.github.io/NanoGS/)-inspired tool intelligently decimates Gaussian splat models. 
* `gaussian_splats_relight_ibl`: Relight Gaussian splat models using image-based lighting techniques.
* `gaussian_splats_sharpen`: Sharpen Gaussian splat scenes (including any attribute).
* `gaussian_splats_source`: Convert point geometry (as defined by `gaussian_splats_import`) into "Gaussian Splat" primitives, enabling their rendering in the viewport. _This is a wrapper around the old `GSplat Source`._
* `gaussian_splats_transform`: Translate, rotate, and scale splats. _Added support for splat scaling and SH rotation via detail or point trasnsformations._
* `gaussian_splats_visualize_boxes`: Visualize Gaussian splats as opaque primitives (box and ellipsoid).

## Early Access Nodes
For even more features, check out our [Early Access](https://github.com/cgnomads/GSOPs/wiki/Early-Access-Content) features.

## Coarse Meshing
GSOPs 2.5 introduced dependency-free coarse meshing for 3D Gaussian Splatting. Coarse meshes are an effective "sparse node graph" for splat editing operations.

The following utilities are available to assist in the meshing process:
* `gaussian_splats_apply_normals`: Transfer normals from a coarse mesh to splats (e.g., for relighting).
* `splat_mesh_from_point_cloud`: Generate a mesh from a geometry with normals and the splat point cloud (i.e., often a part of coarse mesh refinement).
* `splat_mesh_from_vdb`: Generate a mesh from a VDB.
* `gaussian_splats_prepare_for_vdb`: Perform common filtering and smoothing operations on splats to assist in the meshing process.
* `gaussian_splats_vdb_slice`: Extract geometry from a cross-section of a VDB (e.g., to fill holes with `splats_from_polygons`).
* `vdb_from_gaussian_splats`: Create a VDB from Gaussian Splats (i.e., to generate a coarse mesh).

Read more about coarse meshing [here](https://github.com/david-rhodes/GSOPs/wiki/Coarse-Meshing-Guidelines).

## Toys
GSOPs 2.5 also introduced new "toys" for your convenience. **These toys are undocumented and experimental!** However, [example scenes](https://github.com/david-rhodes/GSOPs/tree/develop/hip) are available for your reference.
* `gaussian_splats_advect`: Advect Gaussian splats using a velocity field.
* `gaussian_splats_font`: Create text from Gaussian splats.
* `gaussian_splats_jellify`: Perform softbody (Vellum) simulation on Gaussian splats using a coarse mesh.