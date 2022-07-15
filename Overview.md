```@asymmetrik/ngx-leaflet``` is a compact and extensible library for integrating [Leaflet](http://leafletjs.com) maps into [Angular.io](https://angular.io) applications. In this article, we introduce it and some of its features.

> ngx-leaflet allows external libraries to easily extend functionality without having to modify or duplicate the core library

Leaflet has a huge library of third-party plugins, which include everything from drawing to heat maps to navigation aids. ngx-leaflet allows external libraries to easily extend functionality without having to modify or duplicate the core library. This is a core design principle of ours - doing things this way keeps the library small and focused while allowing others to develop at their own pace. Fortunately, Angular.io makes this really easy.

## Getting Started
We've published the library to [npm under the name @asymmetrik/ngx-leaflet](https://www.npmjs.com/package/@asymmetrik/ngx-leaflet). The best way to get started is to check out the [Github page](https://github.com/Asymmetrik/ngx-leaflet), where you can read the docs, request help, or submit issues. In addition, you can clone the Git repo and run the demo to see it in action and play around with several examples. Just follow these instructions:

### Prerequisites
- Install Git
- Install NPM
![68747470733a2f2f6173796d6d657472696b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031372f31302f6e67782d6c6561666c65742d64332e706e67](https://user-images.githubusercontent.com/480701/179283346-c3ae42b7-d406-4e19-85c1-d112664aaa6f.png)
![68747470733a2f2f6173796d6d657472696b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031372f31302f6e67782d6c6561666c65742d647261772e706e67](https://user-images.githubusercontent.com/480701/179283348-48df40e6-df54-4e29-b3f5-06358c63266f.png)
![68747470733a2f2f6173796d6d657472696b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031372f31302f6e67782d6d61726b6572636c75737465722e706e67](https://user-images.githubusercontent.com/480701/179283351-e009ad87-caf0-49fb-9f8c-59d714a1204d.png)
![68747470733a2f2f6173796d6d657472696b2e636f6d2f77702d636f6e74656e742f75706c6f6164732f323031372f31302f6e67782d6c6561666c65742d64656d6f2e706e67](https://user-images.githubusercontent.com/480701/179283352-3a26da27-2370-4114-8b59-553125a4fa5b.png)


Once you're good with the prerequisites, clone the repo and run the demo app:
```
# Clone the Repository
$ git clone git@github.com:Asymmetrik/ngx-leaflet.git

# Install the dependencies
$ cd ngx-leaflet
$ npm install

# Run the tutorial application
$ npm run demo
```

At this point, you should be able to go to [http://localhost:4200](http://localhost:4200) to see a demo of the basic functionality of the library. This includes adding custom layers, markers, layer controls, controlling zoom and center position, and using structural directives to control layer visibility. Below is a screenshot of one of the examples from the demo.

![screenshot of the ngx-leaflet demo application](https://asymmetrik.com/wp-content/uploads/2017/10/ngx-leaflet-demo.png)

## Check out the other extensions...
In addition to the core library, there are several projects that extend ngx-leaflet to integrate other third-party Leaflet libraries. At the time of writing, these include:


### Leaflet.markercluster
You can find ```@asymmetrik/ngx-leaflet-markercluster``` on [Github](https://github.com/Asymmetrik/ngx-leaflet-markercluster) and [npm](https://www.npmjs.com/package/@asymmetrik/ngx-leaflet-markercluster). This project extends ngx-leaflet to add support for [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster). The screenshot below shows the plugin in use with ngx-leaflet.

![screenshot of the ngx-leaflet-markercluster demo application](https://asymmetrik.com/wp-content/uploads/2017/10/ngx-markercluster.png)

### Leaflet.draw
You can find ```@asymmetrik/ngx-leaflet-draw``` on [Github](https://github.com/Asymmetrik/ngx-leaflet-draw) and [npm](https://www.npmjs.com/package/@asymmetrik/ngx-leaflet-draw). This project extends ngx-leaflet to add support for [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw). The following screenshot shows the plugin in use with ngx-leaflet.

![screenshot of the ngx-leaflet-draw demo application](https://asymmetrik.com/wp-content/uploads/2017/10/ngx-leaflet-draw.png)

### Leaflet D3 Hexbins and Pings
You can find ```@asymmetrik/ngx-leaflet-d3``` on [Github](https://github.com/Asymmetrik/leaflet-d3) and [npm](https://www.npmjs.com/package/@asymmetrik/leaflet-d3). This project extends ngx-leaflet to add support for [leaflet-d3](https://github.com/Asymmetrik/leaflet-d3), which provides support for d3-hexbin layers and animated map pings. Finally, the screenshot below shows the plugin in use with ngx-leaflet.

![screenshot of the ngx-leaflet-d3 demo application](https://asymmetrik.com/wp-content/uploads/2017/10/ngx-leaflet-d3.png)


## Want more?
If you want to get started, you can check out [our tutorial](https://asymmetrik.com/ngx-leaflet-tutorial-angular-cli/) on using ngx-leaflet in Angular CLI projects.
