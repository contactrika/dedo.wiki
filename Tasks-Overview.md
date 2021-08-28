



## Static Tasks
See more in **[Task Overview](https://github.com/yonkshi/dedo_assets/tree/main/assets/rview)**

We provide a set of 10 tasks involving deformable objects, most tasks contains 5 handmade deformable objects. 
There are also two procedurally generated tasks, `ButtonProc` and `HangProcCloth`, in which the deformable objects are procedurally generated. 
Furthermore, to improve generalzation, the `v0` of each task will randomizes textures and meshes.

All tasks have `-v1` and `-v2` with a particular choice of meshes and textures
that is not randomized. Most tasks have versions up to `-v5` with additional
mesh and texture variations.

Tasks with procedurally generated cloth (`ButtonProc` and `HangProcCloth`)
generate random cloth objects for all versions (but randomized textures only
in `v0`).



### HangBag
![images/gifs/HangGarment-v1.gif](https://github.com/yonkshi/dedo_assets/blob/main/assets/gifs/HangBag-v1_0.gif?raw=true)
```
python -m dedo.demo_preset --env=HangBag-v1 --viz
```
`HangBag-v0`: selects one of 108 bag meshes; randomized textures

`HangBag-v[1-3]`: three bag versions with textures shown below:

![images/imgs/hang_bags_annotated.jpg](https://github.com/yonkshi/dedo_assets/blob/main/assets/images/imgs/hang_bags_annotated.jpg?raw=true)


### HangGarment
![images/gifs/HangGarment-v1.gif](images/gifs/HangGarment-v1_0.gif)
```
python -m dedo.demo_preset --env=HangGarment-v1 --viz
```
`HangGarment-v0`: hang garment with randomized textures 
(a few examples below):

![images/gifs/HangGarment-v1.gif](images/gifs/HangGarment-v1_0.gif)

`HangGarment-v[1-5]`: 5 apron meshes and texture combos shown below:

![images/imgs/hang_garments_5.jpg](images/imgs/hang_garments_5.jpg)


`HangGarment-v[6-10]`: 5 shirt meshes and texture combos shown below:

![images/imgs/hang_shirts_5.jpg](images/imgs/hang_shirts_5.jpg)


### HangProcCloth
![images/gifs/HangGarment-v1.gif](images/gifs/HangProcCloth-v1_0.gif)
```
python -m dedo.demo_preset --env=HangProcCloth-v1 --viz
```
`HangProcCloth-v0`: random textures, 
procedurally generated cloth with 1 and 2 holes.

`HangProcCloth-v[1-2]`: same, but with either 1 or 2 holes

![images/imgs/hang_proc_cloth.jpg](images/imgs/hang_proc_cloth.jpg)

### Buttoning
![images/gifs/HangGarment-v1.gif](images/gifs/Button-v1_0.gif)
```
python -m dedo.demo_preset --env=Button-v1 --viz
```
`ButtonProc-v0`: randomized textures and procedurally generated cloth with 
2 holes, randomized hole/button positions.

`ButtonProc-v[1-2]`: procedurally generated cloth, 1 or two holes.

![images/imgs/button_proc.jpg](images/imgs/button_proc.jpg)

`Button-v0`: randomized textures, but fixed cloth and button positions.

`Button-v1`:  fixed cloth and button positions with one texture 
(see image below):

![images/imgs/button.jpg](images/imgs/button.jpg)


### Hoop
![images/gifs/HangGarment-v1.gif](images/gifs/Hoop-v1_0.gif)
```
python -m dedo.demo_preset --env=Hoop-v1 --viz
```
`Hoop-v0`: randomized textures
`Hoop-v1`: pre-selected textures
![images/imgs/hoop_and_lasso.jpg](images/imgs/hoop_and_lasso.jpg)
### Lasso
![images/gifs/HangGarment-v1.gif](images/gifs/Lasso-v1_0.gif)
```
python -m dedo.demo_preset --env=Lasso-v1 --viz
```
`Lasso-v0`: randomized textures
`Lasso-v1`: pre-selected textures




### DressBag
![images/gifs/HangGarment-v1.gif](images/gifs/DressBag-v1_0.gif)
```
python -m dedo.demo_preset --env=DressBag-v1 --viz
```
`DressBag-v0`, `DressBag-v[1-5]`: demo for `-v1` shown below

![images/imgs/dress_bag.jpg](images/imgs/dress_bag.jpg)

Visualizations of the 5 backpack mesh and texture variants for `DressBag-v[1-5]`:

![images/imgs/backpack_meshes.jpg](images/imgs/backpack_meshes.jpg)
### DressGarment
![images/gifs/HangGarment-v1.gif](images/gifs/DressGarment-v1_0.gif)
```
python -m dedo.demo_preset --env=DressGarment-v1 --viz
```
`DressGarment-v0`, `DressGarment-v[1-5]`: demo for `-v1` shown below

![images/imgs/dress_garment.jpg](images/imgs/dress_garment.jpg)

### Mask

```
python -m dedo.demo_preset --env=Mask-v1 --viz
```

`Mask-v0`, `Mask-v[1-5]`: a few texture variants shown below:
