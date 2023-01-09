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