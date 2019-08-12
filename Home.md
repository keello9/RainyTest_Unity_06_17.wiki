RainyTest

I worked from 20190615-20190617 (about 8 hours)

Requires the raindrops flow along the real-time rotate direction of assets 

**Software**
    Unity 3d - version 2018.3.6f1 Personal

**This project include：**

1.Rainy weather vfx
   - Trail of rain
   - Rain drop
   - Static rain
   - Fog

2.Shader - floor shader
   - Water ripple
   - Puddle
![image](https://user-images.githubusercontent.com/50227522/62851045-6b15d080-bd17-11e9-9fcc-1663bba48212.png)
![image](https://user-images.githubusercontent.com/50227522/62851100-98fb1500-bd17-11e9-84f5-40cc2b25bb60.png)

3.Shader - realtime raining shader mapping to assets
   - Shader: camera rander texture transfer to Normal texture, blend with base normal
   - Camera: Black BG + Set camera rander texture to target texture
   *Camera rander texture only generate while playing

**TBD**
   - [B - priority]Interaction with the direction of rain ripples
   - [B - priority]Storm clouds
   - [C - priority]Add multiply rain drop textures
   - [A - priority]Check the PBR shaders
   - [C - priority]Check Shader budget

**What's my gain**
   - Learn to use shader graph
   - Learn to create realtime mapping shader
   - Thinking of rainy effect

**Reference**
(Youtube)
   - Window Rain Drop Effect_ Unity Shader Tutorial
   - How to BUILD _ EXPORT your Game in Unity (Windows _ Mac _ WebGL)
   - Unity Shadergraph_ Rain Drop Ripples!
   - Unity VFX - Realistic Rain (Particle System Tutorial)