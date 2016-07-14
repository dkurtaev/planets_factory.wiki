Target lifecycle statuses:

|Name|Badge|Description|
|----|-----|-----------|
| Do!|![](https://img.shields.io/badge/status-action-brightgreen.svg?style=plastic)| Writing code without any doubts. Just do it!|
| Check|![](https://img.shields.io/badge/status-check-yellow.svg?style=plastic)| Check what is done, what not. Why is not?|
| Act|![](https://img.shields.io/badge/status-act-orange.svg?style=plastic)| Use results from Check step for correcting plans.
| Plan| ![](https://img.shields.io/badge/status-plan-blue.svg?style=plastic)| Make new plans to the future. Think that next lifecycle iteration is a new life of your project.|
Current state: ![](https://img.shields.io/badge/status-action-brightgreen.svg?style=plastic)

***

Update: 2016.06.27
### What is done
* Implemented icosphere drawing.
* Initial project architecture as engine library includes GLView, GLViewListener.
* Implemented few editor manipulations: camera movement, vertices colorizer (by vertex attribute).

### What is not done
* Terrain manipulations as vertices moving by icosphere normal.  
Undone due priority of first implementation with vertices colorizer.

### Plans
- [ ] Experiments with different layout managers for buttons.
- [ ] Saving/Loading model using internal editor file format.
- [ ] Speedup icosphere building (> 3 splits) or add usage with prebuilt mesh.
- [x] Add icosphere texturing. Find optimal texture packing.
- [x] Current vertices colorizing by vertex attributes non smooth. Use textures as canvas.
- [ ] ![](https://img.shields.io/badge/-act-orange.svg) Terrain manipulations as vertices moving by icosphere normal.

**Issues:**  
Texturing, drawing via textures, [#10](/dkurtaev/planets_factory/issues/10).

***

Update: 2016.07.13
### What is done
* Implemented icosphere texturing.
* Drawing on icosphere via textures.

### What is not done
* Buttons layout.  
Current stack-type actions view allows freeze this activity until is not a lot of buttons.
* Saving/Loading models.
* Speedup icosphere extension.
* Terrain manipulations.

### Plans
- [ ] ![](https://img.shields.io/badge/2-act-orange.svg) Terrain manipulations as vertices moving by icosphere normal
- [ ] ![](https://img.shields.io/badge/-act-orange.svg) Saving/Loading model using internal editor file format.
- [ ] ![](https://img.shields.io/badge/-act-orange.svg) Speedup icosphere building (> 3 splits) or add usage with prebuilt mesh.
- [ ] Remove drawing artifacts.
- [ ] Speedup drawing on large textures (starts from 1024x512).
- [ ] Add metrics view: fps, number of vertices/trianlges, texture data, model size after saving.
- [ ] Add hotkeys support.
- [ ] Experiments with camera. Try change "look at" point when camera nearer/farther to planet.
- [ ] Think about objects adding. For example, grass.

**Issues:**  
Drawing artifacts, [#18](/dkurtaev/planets_factory/issues/18).  
Hotkeys, [#20](/dkurtaev/planets_factory/issues/20).