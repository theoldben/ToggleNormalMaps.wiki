## What it does
[![Demo Video](https://i.imgur.com/qrPXD25.png)](https://i.imgur.com/l0AfYFC.mp4)
Link to [Demo Video](https://i.imgur.com/l0AfYFC.mp4)  

The coconut tree leaves have normal maps applied. Performance drops to around 4FPS.  
After muting the normals node, they are no longer recalculated and performance goes up to around 35FPS.  

[Original Blender Developer Bug Report](https://developer.blender.org/T64458)

## Installation
![Installing Mute Shader Nodes Add-On](https://imgur.com/Vgc0wRc.png)
* Open Preferences
* Click Install Button
* Locate .py file
* _Check Activation Box_ in Add-On List

## Usage
![Toggle Normal Map Nodes Usage: View in Shader Editor](https://i.imgur.com/7SS9RE1.png)
* Open _Shader Editor_
* If not open, expand _Tool Menu_ (T)
* Hit **On** to un-mute all Normal Nodes, **Off** to mute them and **Toggle** to Switch their states