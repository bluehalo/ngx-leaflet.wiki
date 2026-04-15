> ⚠️ **This wiki is deprecated.** Up-to-date documentation is now maintained in the
> [`docs/` folder](https://github.com/bluehalo/ngx-leaflet/tree/master/docs) of the repository.
> The content below may be outdated.

## Overview
```@asymmetrik/ngx-leaflet``` is a compact and extensible library for integrating [Leaflet](http://leafletjs.com) maps into [Angular.io](https://angular.io) applications. In this article, we introduce it and some of its features.

> ngx-leaflet allows external libraries to easily extend functionality without having to modify or duplicate the core library

Leaflet has a huge library of third-party plugins, which include everything from drawing to heat maps to navigation aids. ngx-leaflet allows external libraries to easily extend functionality without having to modify or duplicate the core library. This is a core design principle of ours - doing things this way keeps the library small and focused while allowing others to develop at their own pace. Fortunately, Angular.io makes this really easy.

## Getting Started
We've published the library to [npm under the name @asymmetrik/ngx-leaflet](https://www.npmjs.com/package/@asymmetrik/ngx-leaflet). The best way to get started is to check out the [Github page](https://github.com/BlueHalo/ngx-leaflet), where you can read the docs, request help, or submit issues. In addition, you can clone the Git repo and run the demo to see it in action and play around with several examples. Just follow these instructions:

### Install Prerequisites
- Install Git
- Install NPM

### Clone and Run the Demo
Once you're good with the prerequisites, clone the repo and run the demo app:
```
# Clone the Repository
$ git clone git@github.com:BlueHalo/ngx-leaflet.git

# Install the dependencies
$ cd ngx-leaflet
$ npm install

# Run the tutorial application
$ npm run demo
```

At this point, you should be able to go to [http://localhost:4200](http://localhost:4200) to see a demo of the basic functionality of the library. This includes adding custom layers, markers, layer controls, controlling zoom and center position, and using structural directives to control layer visibility. Below is a screenshot of one of the examples from the demo.

![screenshot of the ngx-leaflet demo application](https://user-images.githubusercontent.com/480701/179283352-3a26da27-2370-4114-8b59-553125a4fa5b.png)

## Plugins and Extensions
In addition to the core library, there are several projects that extend ngx-leaflet to integrate other third-party Leaflet libraries. At the time of writing, these include:


### Leaflet.markercluster
You can find ```@asymmetrik/ngx-leaflet-markercluster``` on [Github](https://github.com/BlueHalo/ngx-leaflet-markercluster) and [npm](https://www.npmjs.com/package/@asymmetrik/ngx-leaflet-markercluster). This project extends ngx-leaflet to add support for [Leaflet.markercluster](https://github.com/Leaflet/Leaflet.markercluster). The screenshot below shows the plugin in use with ngx-leaflet.

![screenshot of the ngx-leaflet-markercluster demo application](https://user-images.githubusercontent.com/480701/179283351-e009ad87-caf0-49fb-9f8c-59d714a1204d.png)

### Leaflet.draw
You can find ```@asymmetrik/ngx-leaflet-draw``` on [Github](https://github.com/BlueHalo/ngx-leaflet-draw) and [npm](https://www.npmjs.com/package/@asymmetrik/ngx-leaflet-draw). This project extends ngx-leaflet to add support for [Leaflet.draw](https://github.com/Leaflet/Leaflet.draw). The following screenshot shows the plugin in use with ngx-leaflet.

![screenshot of the ngx-leaflet-draw demo application](https://user-images.githubusercontent.com/480701/179283348-48df40e6-df54-4e29-b3f5-06358c63266f.png)

### Leaflet D3 Hexbins and Pings
You can find ```@asymmetrik/ngx-leaflet-d3``` on [Github](https://github.com/BlueHalo/leaflet-d3) and [npm](https://www.npmjs.com/package/@asymmetrik/leaflet-d3). This project extends ngx-leaflet to add support for [leaflet-d3](https://github.com/BlueHalo/leaflet-d3), which provides support for d3-hexbin layers and animated map pings. Finally, the screenshot below shows the plugin in use with ngx-leaflet.

![screenshot of the ngx-leaflet-d3 demo application](https://user-images.githubusercontent.com/480701/179283346-c3ae42b7-d406-4e19-85c1-d112664aaa6f.png)

## Want more?
If you want to get started, you can check out [our tutorial](https://github.com/BlueHalo/ngx-leaflet/wiki/Getting-Started-Tutorial) on using ngx-leaflet in Angular CLI projects.
