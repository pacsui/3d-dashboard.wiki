# Welcome to the GRACE (**Gra**phical **C**ampus **E**xploration) wiki!

![img](https://user-images.githubusercontent.com/37984032/209671877-c3c109d3-fe00-42ed-a0cd-fa09aa324a9d.png)

This is an openworld (campus) exploration game for exploring deployed nodes in IIIT Hyderabad. This game is built using opensource Game Engine Godot along with map data taken from OpenStreetMaps API.

## Gameplay

This is a third person styled game which revolves around main character (Gracy/Athena/Saraswathi) exploring the campus and looking out for nodes planted across campus. The game also has links to internal IIITH OneM2M server which leads it to live update the campus lighting and node data values.

![image](https://user-images.githubusercontent.com/37984032/211262236-182c2c2e-1033-4678-9e7c-1d06a02a38f6.png)

## Configuration Settings

Some configuration settings have been provided ingame via the settings page ```ESC```

![image](https://user-images.githubusercontent.com/37984032/211265597-05e21b3b-7eb7-48f1-8c6f-1bc6f537a840.png)

Node configuration is provided by a JSON file ```res://thedata.json``` which is fetched from a server via a GET request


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

