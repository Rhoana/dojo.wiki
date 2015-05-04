The goal for Dojo v0.2 is to let interns efficiently use the software during the summer on Alyssa's data. The data will most likely be "P3" (still not segmented right now) but for development, I will use Alyssa's PC1_Iteration_4 data.

Overall: Dojo should be a slim and easy to use tool

We need:

* Undo/Redo system
* disable multi-user access
* Keep the 1k x 1k limitation and split data into cubes. Spawn a dojo instance for each keep
* add 2D merging (3D already exists)
* improve 2D splits to move along slices
* add "relabel" functionality to keep it simple and still be able to resolve connected-component 3D merge situations
* add cell type annotation