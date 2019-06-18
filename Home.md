IGGTest
I worked from 20190615-20190617 (about 8 hours)
Requires the raindrops flow along the real-time rotate direction of assets 

Software - 
    Unity 3d - version 2018.3.6f1 Personal

This project include：
1.Rainy weather vfx
   - Trail of rain
   - Rain drop
   - Static rain
   - Fog

2.Shader - floor shader
   - Water ripple
   - Puddle

3.Shader - realtime raining shader mapping to assets
   - Shader: camera rander texture transfer to Normal texture, blend with base normal
   - Camera: Black BG + Set camera rander texture to target texture
   *Camera rander texture only generate while playing

TBD - 
1.[B - priority]Interaction with the direction of rain ripples
2.[B - priority]Storm clouds
3.[C - priority]Add multiply rain drop textures
4.[A - priority]Check the PBR shaders
5.[C - priority]Check Shader budget

What's my gain -
1.Learn to use shader graph
2.Learn to create realtime mapping shader
3.Thinking of rainy effect

Reference - 
(Youtube)
1.Window Rain Drop Effect_ Unity Shader Tutorial
2.How to BUILD _ EXPORT your Game in Unity (Windows _ Mac _ WebGL)
3.Unity Shadergraph_ Rain Drop Ripples!
4.Unity VFX - Realistic Rain (Particle System Tutorial)