# BodyParts3D skeleton atlas

BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International.

The source is the 4.0 IS-A polygon archive `isa_BP3D_4.0_obj_99.zip` and its element membership table `isa_element_parts.txt` from the [Life Science Database Archive](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/download.html). Use and redistribution are governed by [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). See the [archive's license notice](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/lic.html).

Alpine Lab selected 248 element surfaces, closed the fingers around the pole grips, simplified each mesh, baked local occlusion, converted to metres and batched the surfaces into 23 animated segments. Each finger segment is rotated about its measured joint. The thumb and four fingers are fitted to opposite sides of the same pole handle used in the clothed view. The local glTF binary retains the element identifiers. Each frame fits these reference surfaces to the demonstrator's joint positions. The original data describe the reference anatomy. The ski motion and retargeting are adaptations by this project.

Each foot is rotated as one rigid group about its ankle pivot. The underside of the calcaneus and the first and fifth metatarsal heads define the sole plane. Within that plane, the direction from the heel to the second toe points toward the ski tip.

To reproduce the atlas, install NumPy and fast-simplification 0.2.0 and run from the repository root:

```sh
python3 scripts/pack-skeleton.py isa_BP3D_4.0_obj_99.zip isa_element_parts.txt public/anatomy/skeleton.glb
```
