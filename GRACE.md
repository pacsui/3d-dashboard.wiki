# Welcome to the GRACE (**Gra**phical **C**ampus **E**xploration) wiki!

![img](https://user-images.githubusercontent.com/37984032/209671877-c3c109d3-fe00-42ed-a0cd-fa09aa324a9d.png)

This is an openworld (campus) exploration game for exploring deployed nodes in IIIT Hyderabad. This game is built using opensource Game Engine Godot along with map data taken from OpenStreetMaps API.

<hr>

## Gameplay

This is a third person styled game which revolves around main character (Gracy/Athena/Saraswathi) exploring the campus and looking out for nodes planted across campus. The game also has links to internal IIITH OneM2M server which leads it to live update the campus lighting and node data values.

![image](https://user-images.githubusercontent.com/37984032/211262236-182c2c2e-1033-4678-9e7c-1d06a02a38f6.png)

## Configuration Settings

Some configuration settings have been provided ingame via the settings page ```ESC```

![image](https://user-images.githubusercontent.com/37984032/211265597-05e21b3b-7eb7-48f1-8c6f-1bc6f537a840.png)

Node configuration is provided by a JSON file ```res://thedata.json``` which is fetched from a server via a GET request

## Project Organization

The main folder structure of this project 
```.
├── addons
│   ├── DrunkBull.SuperChart
│   └── scatter
├── Chars
├── Demo
├── godwaita
├── images
├── imgs
├── Models
├── Prefabs
│   └── CampusModels
├── Resources
│   ├── Fonts
│   ├── MousePointers
│   ├── Music
│   └── spritesheet
├── Scenes
└── Scripts
```

### addons 

This folder consists of required addons for this project:

-  [HungryProton/Scatter](https://github.com/HungryProton/scatter)
-  [DeanNevan/Godot-2D-Super-Chart](https://github.com/DeanNevan/Godot-2D-Super-Chart)

### Chars

This folder contains necessary models, animations and textures required for main character.

### godwaita

[Godwaita](https://gitlab.com/zehkira/godwaita) is a theme used for UI elements, replicating the GTK theme of gnome in godot.

### images

This contains images and textures required for all the materials, To reduce size of generated Pck files, Textures here can be compressed/ lowered in resolution. The default floor texture is 4K `(4096x4096)` and  building textures are 2K `(2048x2048)`. 
The UI element textures including Node Textures and Crosshairs are also
> Reducing the textures may lead to them looking blurry due to bilinear filtering being applied

### Models

This folder consists of all the required models in game (Excluding characters models which are placed under ```res://Chars/``` folder),
All the material elements are placed here as well.

> .glb is the only properly supported format.

### Prefabs

Prefabs consists of all the prefabricated units that make up the game. The important prefabs include 

- #### ```PlayerTemplate.tscn```

> Inherits KinematicBody

This is the player controller prefab, Consisting of Camera controller and Player controller scripts.
Changing the walk/run/Jump speeds, their animations can be done here.

![image](https://user-images.githubusercontent.com/37984032/211270011-986f5f22-deb6-4efb-9d62-3ef83efb4417.png)


- ####  ```Showdata.tscn```

This is the node previewing prefab which handles all the API with onem2m server, Showcasing UI element and graphing.

![image](https://user-images.githubusercontent.com/37984032/211271144-b3198f0a-b3f9-4a08-a2c2-9757c0f1675a.png)

- ####  ```warper.tscn``` ```teleporter.tscn```

These are the player position modifying effects present in game,
warper modifies the player's position essentially warping them, teleporter modifies player's velocity giving them jump boost.

> teleporter.tscn started off as an actual teleporter which works like portal 2's portal but time crunch got it to just act as a jump pad.

![image](https://user-images.githubusercontent.com/37984032/211271897-1c1400e6-100c-4e6e-ac18-049899a950c9.png)

They essentially work the same manner by detecting collisions around a cylindrical area and then modifying physics properties of anything that enters the designated area.

- ####  ```DynamicNodeLoader.tscn```

This is essentially a core prefab which loads all the onem2m nodes from a dedicated JSON file mentioned about in [configuration-settings](#configuration-settings)

![image](https://user-images.githubusercontent.com/37984032/211272834-d58675bf-9793-492a-8ab8-7b39d3fd1d4d.png)

> This value can be adjusted in settings panel.

- ####  ```CampusMeshes.tscn```

This contains the campus 3D models arranged in a packedscene to be instanced on demand. 

### Resources

This contains the resources for many prefabs, unlike Models this contains non 3D related resources such as fonts,music,cursor icons..etc.
They are categorized under their respective folders.

```
Resources
├── Fonts
├── MousePointers
├── Music
└── spritesheet
```

### Scenes

Scenes consists of playable scenes, which they are 2 currently,
```  
. *.tscn
├── LAB.tscn
└── TestBed.tscn
```

- ####  ```LAB.tscn```

Smart City Living Lab actual room modelled based on references.

- ####  ```TestBed.tscn```

Main IIIT Campus playable scene.

<hr>

## Backend proxy server

Due to this being run on web doing HTTP requests, Cross origin policy has to be properly setup. Due to limited access in IIIT, a proxy server was setup to mimic as onem2m server using flask.

### [iiit-misc/Servers/proxy_onem2m](https://github.com/itspacchu/iiit-misc/tree/main/Servers/proxy_onem2m)

> This can be setup much better using nginx and using add_header option, This is a quick and dirty implementation for quick prototyping.

`http://dashboard.iiit.prashantnook.in` uses `https://onem2m.iiit.prashantnook.in` as its backend proxy server.


## Compiling for Web

[Godot Docs for exporting for web](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_web.html) talk about how to setup project for exporting for web. Consider switching the renderer to GLES2 as GLES3 has minimal support for web.

An export preset has already been configured for web exports
```yaml
[preset.0]
name="HTML5"
platform="HTML5"
runnable=true
custom_features=""
export_filter="all_resources"
include_filter=""
exclude_filter=""
export_path="Exports/index.html"
script_export_mode=1
script_encryption_key=""
```

Simply run ```godot --path {REPO PATH} --export HTML5``` will start compiling project for web.
This will create a folder ```Exports``` as defined in this config path ```export_path="Exports/index.html"```, For automation of exports for build systems change this path where html and pck files must be exported to.

A basic build system has been setup in github actions (which is currently broken)

<hr>

## Running the server

I have tested local builds by using python's http server ```python -m http.server```.

For production using a Webserver such as Nginx/Apache is recommended. For the test production build on ```dashboard.iiit.prashantnook.in```, its running nginx. 
```nginx
server {
		server_name dashboard.iiit.prashantnook.in;
		root /home/ubuntu/godot/dashboard;
		add_header 'Cross-Origin-Embedder-Policy' 'require-corp';
                add_header 'Cross-Origin-Opener-Policy' 'same-origin';
                add_header 'Access-Control-Allow-Origin' '*';
		index index.html;
		try_files $uri /index.html;

}
```
