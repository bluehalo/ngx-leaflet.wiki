One of the awesome things about Leaflet is that it is extensible and customizable. There are hundreds of plugins that add custom layers, controls, and utilities. This is a large part of why Leaflet is so popular and why we built ngx-leaflet.

We get a lot of questions about Leaflet plugin integration on <a href="https://github.com/Asymmetrik/ngx-leaflet/issues?utf8=%E2%9C%93&q=is%3Aissue+label%3A%22help+wanted%22">Github</a> and <a href="https://stackoverflow.com/questions/tagged/ngx-leaflet">Stack Overflow</a>. Often, we'll include a ton of example code and configuration in the answers, but it isn't centrally located or easy to find. As a result, we made a <a href="https://github.com/Asymmetrik/ngx-leaflet-tutorial-plugins">project on GitHub</a> as a central location for integration examples. This article provides an intro to the ngx-leaflet-tutorial-plugins project and describes the process of Leaflet plugin integration with ngx-leaflet.


<h3>Introduction</h3>
In the <a href="https://github.com/Asymmetrik/ngx-leaflet-tutorial-plugins">ngx-leaflet-tutorial-plugins project</a>, you'll find several projects that show how to integrate ngx-leaflet with different Leaflet plugins. Each project has a working Angular CLI example as well as a README with instructions. The included projects are listed below. If we haven't covered the specific plugin you're interested in, you can still review this article and the example projects for helpful information.

<h4>Leaflet.Coordinates</h4>
<a href="https://github.com/MrMufflon/Leaflet.Coordinates">Leaflet.Coordinates</a href> is a custom control that displays the coordinates of the mouse on the map. In addition, the user can drop markers at specific locations and see the coordinates of the position.

<img alt="Leaflet.Coordinates displays the current mouse coordinates on the map" src="https://asymmetrik.com/wp-content/uploads/2018/01/coordinates_1.png"/>
<br/>


<h4>Leaflet.Path.Transform</h4>
<a href="https://github.com/w8r/Leaflet.Path.Transform">Leaflet.Path.Transform</a> extends existing Leaflet functionality. It allows users to drag, rotate, and scale vector features on the map.

<img alt="Leaflet.Path.Transform adds the ability to manipulate vector features on the map" src="https://asymmetrik.com/wp-content/uploads/2018/01/pathtransform_1.png"/>
<br/>


<h4>Leaflet.TimeDimension</h4>
<a href="https://github.com/socib/Leaflet.TimeDimension">Leaflet.TimeDimension</a> is a really cool plugin that allows you to present time-based animated map features (e.g., time-based weather radar). And, it provides controls so the user can start and stop playback.

<img alt="Leaflet.TimeDimension provides animated playback of map features" src="https://asymmetrik.com/wp-content/uploads/2018/01/timedimension_1.png"/>
<br/>


<h4>heatmap.js</h4>
<a href="https://www.patrick-wied.at/static/heatmapjs/">heatmap.js</a> adds custom heatmap layers to Leaflet.

<img alt="heatmap.js presents data as a heatmap overlay on top of the map" src="https://asymmetrik.com/wp-content/uploads/2018/01/heatmap_1.png"/>
<br/>


<h3>Working with Leaflet Plugins and Angular.io</h3>
Leaflet plugins extend the functionality of Leaflet. Often, they add custom controls, layers, or utilities. Using Leaflet plugins outside of Angular is simple when Leaflet is exposed as the <code>L</code> variable. But, it gets more complicated with module systems (e.g., UMD, ES6 Modules, etc.), module bundlers (e.g., Webpack, Rollup, etc.), and Typescript. The rest of this article presents the general process of integrating Leaflet plugins into Angular CLI projects that use ngx-leaflet.


<h3>Installation and Dependency Management</h3>
The first step is installing the code for the plugin. Often, it's available via <a href="https://www.npmjs.org">npm</a>. If it is, you can simply install it:

<pre class="code">
# Install via npm
$ npm install leaflet-timedimension

# Install via yarn
$ yarn add leaflet-timedimension
</pre>

Unfortunately, not all dependencies are available as packages on npm. Some are only available via Bower.io or only as a download. In those cases, you need to download/install the files and place them directly in your project (i.e., in a directory).


<h3>Importing the Plugin Library</h3>
Next, you need to get the plugin code into your project. Leaflet plugins vary widely in how they are packaged. Some use ES6 modules. Most use a specific module system like UMD. But others are simply scripts that modify the global <code>L</code> variable.

Angular CLI is pretty flexible about supporting libraries that are exported using various module systems (or no module system at all). So, it's usually just a matter of figuring out the right method of importing the library.

<h4>ES6 Modules</h4>
These are the easiest because you can perform named imports of Leaflet and of the plugin you want to use. Nothing special is necessary, so it's not very exciting, eh?

<h4>Plugins that modify a global L variable</h4>
In this case, you have to import the whole Leaflet module into <code>L</code>. Then, you import the plugin library for side-effects. This is illustrated in the following snippet taken from the <code>leaflet-path-transform</code> example:

<pre class="code">
import { Component } from '@angular/core';

// Import Leaflet into L 
import * as L from 'leaflet';

// Import the plugin libraries so they will modify L
import 'leaflet-path-transform';
import 'leaflet-path-drag';

@Component({
...
</pre>


<h4>What if the plugin is not an npm package?</h4>
Sometimes plugins aren't npm packages, or don't name a main file in <code>package.json</code>. As a result, you may need to reference the file using a relative file path. This will force Webpack to bundle the file, allowing it to modify <code>L</code>. This is the case with <code>leaflet-timedimension</code>:

<pre class="code">
import { Component } from '@angular/core';

// Import Leaflet into L
import * as L from 'leaflet';

// Import the plugin library file directly, so it will change L
import '../../node_modules/leaflet-timedimension/dist/leaflet.timedimension.src.js';

@Component({
...
</pre>


<h4>What if the plugin is in an IIFE or a global script?</h4>
Finally, some plugins (or their dependencies) need to be loaded as global scripts. In these cases, you will need to configure Angular CLI to load them this way. In these cases, you have to modify the <code>scripts</code> property in angular.json like this example from <code>heatmap.js</code>:

<pre class="code">
...
      "scripts": [
        "./node_modules/leaflet/dist/leaflet.js",
        "./node_modules/heatmap.js/build/heatmap.js",
        "./node_modules/leaflet-heatmap/leaflet-heatmap.js"
      ],
...
</pre>


<h3>Dealing with Typings</h3>
The last thing you need to set up is type information. Fortunately, a lot of typings already exist. If they don't, you'll need to create your own.


<h4>Check to see if they already exist</h4>
First, you should see if they are already included in the plugin library. Look in the plugin's <code>package.json</code> file for a <code>typings</code> property. If it's there, you should be good.

Second, check the <a href="https://github.com/DefinitelyTyped/DefinitelyTyped/">DefinitelyTyped project</a> for existing typings for the plugin. If they exist, install them using npm and you're done. Angular CLI will automatically include them in your project.


<h4>Make them yourself</h4>
If you can't find existing typings, you'll need to create your own. But don't worry, it isn't hard. Most plugins (for better or worse) modify the existing Leaflet types. This means that most of the time, you'll add some type info to the existing Leaflet module. You can do this by adding or modifying the <code>/src/typings.d.ts</code> file in your Angular CLI project. The following is an example for <code>Leaflet.Coordinates</code>:

<pre class="code">
// Import Leaflet into L in case you want to reference Leaflet types
import * as L from 'leaflet';

// Declare the leaflet module so we can modify it
declare module 'leaflet' {

  // We want to alter the control namespace
  namespace control {

    // Define minimal type information for the coordinates function
    function coordinates(v: any);

  }
}
</pre>

In this example, we're keeping the typings simple so we can get up and running quickly. But, they are not as easy to work with in the long run. In this example, we exposed the <code>coordinates</code> function but didn't type the input parameter to the function.


<h4>Consider contributing typings back to the community</h4>
If you put in the effort to develop a really good set of type definitions for a Leaflet plugin, you should consider contributing it back to <a href="https://github.com/DefinitelyTyped/DefinitelyTyped">DefinitelyTyped</a>.


<h3>Configure the Plugin</h3>
At this point, you can actually do the work to get the plugin working. This step varies a lot depending on the plugin. Some are layers that you can just create and add to the layers that get added to the map. This is the case with <code>heatmap.js</code>:

<pre class="code">
  heatmapLayer = new HeatmapOverlay({
    radius: 2,
    maxOpacity: 0.8,
    scaleRadius: true,
    useLocalExtrema: true,
    latField: 'lat',
    lngField: 'lng',
    valueField: 'count'
  });

  options = {
    layers: [
      L.tileLayer(...),
      this.heatmapLayer
    ],
    zoom: 4,
    center: L.latLng([ 46.879966, -121.726909 ])
  };
</pre>

In other cases, you have to add a custom control to the map, like with <code>Leaflet.Coordinates</code>. To do this, simply bind a function (in this case <code>onMapReady</code>) to the <code>(leafletMapReady)</code> output binding, create the control, and add it to the map:

<pre class="code">
onMapReady(map: L.Map) {
  L.control.coordinates({}).addTo(map);
}
</pre>


<h3>Every Plugin is Different</h3>
Every plugin has its nuances, so it will take a little investigation to get each to work. But, the <a href="https://github.com/Asymmetrik/ngx-leaflet-tutorial-plugins">plugin tutorials project</a> provides several examples to get you started. If you have specific requests or questions, we monitor <a href="https://stackoverflow.com/questions/tagged/ngx-leaflet">the ngx-leaflet tag on Stack Overflow</a>. Otherwise, we welcome contributions on Github.

<h3>Can we Help You?</h3>
Feel free to <a href="/contact-us">contact us</a> if you think we can help your organization with Leaflet, Angular.io, or other technologies. Or, you can <a href="/careers">check out our opportunities</a> if you're interested in working with these technologies yourself at a great company.