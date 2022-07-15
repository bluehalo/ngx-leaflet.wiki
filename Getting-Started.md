![ngx-leaflet-ngcli-4](https://user-images.githubusercontent.com/480701/179266179-cfb5647e-64d4-471f-a7f4-9084cac88433.png)
![ngx-leaflet-ngcli-3](https://user-images.githubusercontent.com/480701/179266184-6b620131-2c7a-4aed-a026-406529b6ba7f.png)
![ngcli_welcomepage_ng9](https://user-images.githubusercontent.com/480701/179266187-1bbfa99d-f3d2-4a54-909a-57d0b9733bd3.png)
![ngx-leaflet-ngcli-2](https://user-images.githubusercontent.com/480701/179266188-a8ddbcfe-1069-4a22-9ef7-2c67f26d4950.png)

<strong>Updated 2022 - Supports Angular v14</strong>

<h3>Getting Started Tutorial</h3>
If you just want to see a working example, you can find example <a href="https://www.github.com/Asymmetrik/ngx-leaflet-tutorial-ngcli">code on Github</a>. All you need to do is clone the repo, install the dependencies, and run the application using the following commands:

<pre class="code">
# Clone the Repository
$ git clone git@github.com:Asymmetrik/ngx-leaflet-tutorial-ngcli.git

# Install @angular/cli
$ npm install -g @angular/cli

# Install the dependencies with npm
$ cd ngx-leaflet-tutorial-ngcli
$ npm install

# Run the tutorial application
$ ng serve
</pre>

For a complete walkthrough, read on! The following sections walk you through installing the ngx-leaflet plugin, creating a simple map, and adding customer layers and markers.


<h3>Using ngx-leaflet with Angular CLI</h3>
The following walkthrough demonstrates how to create a new project, import and configure the @asymmetrik/ngx-leaflet plugin, and use the plugin to add maps. As previously mentioned, you can find the <a href="https://www.github.com/Asymmetrik/ngx-leaflet-tutorial-ngcli">code for this tutorial on Github</a>.

<h4>Step 1: Creating the @angular/cli Project</h4>
The first step is to install @angular/cli and create a new project.

<pre class="code">
# Install @angular/cli
$ npm install -g @angular/cli

# Create a new project
$ ng new ngx-leaflet-tutorial-ngcli
$ cd ngx-leaflet-tutorial-ngcli
</pre>

Once you've created the project, run it using <code>ng serve</code>.

<pre class="code">
$ ng serve
</pre>

To see the running site, hit the url: <a href="http://localhost:4200">http://localhost:4200</a>. You should see the welcome page:

<div><img style="display: block; margin: auto; border: lightgray 1px solid;" src="https://user-images.githubusercontent.com/480701/179266187-1bbfa99d-f3d2-4a54-909a-57d0b9733bd3.png" alt="screenshot of the Angular CLI welcome page"/></div>

As you make changes to the code, @angular/cli rebuilds and redeploys the code automagically. If it gets out of sync, just kill the process and rerun <code>ng serve</code>. You can read more about @angular/cli <a href="https://github.com/angular/angular-cli">on their Github page</a>.


<h4>Step 2: Install and configure the dependencies</h4>
@asymmetrik/ngx-leaflet depends on <a href="http://leafletjs.com/">Leaflet</a>. Also, you'll need to import the <a href="https://www.npmjs.com/package/@types/leaflet">TypeScript Declaration File for Leaflet</a> since @angular/cli leverages TypeScript.

<pre class="code">
# From inside the project directory, add the dependencies using npm
$ npm install leaflet @asymmetrik/ngx-leaflet
$ npm install --save-dev @types/leaflet@1
</pre>

Note: @asymmetrik/ngx-leaflet@7 supports Angular.io v9. To use earlier versions of Angular.io, check the Changelog section of the README.

Once all the dependencies are installed, the next step is to add the ngx-leaflet module to the Angular project. To do this, add the <code>LeafletModule</code> to <code>AppModule</code> in <code>src/app/app.module.ts</code> as shown below:

<pre class="code">
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
<strong>import { LeafletModule } from '@asymmetrik/ngx-leaflet';</strong>
import { AppComponent } from './app.component';

@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule,
    <strong>LeafletModule</strong>
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }
</pre>

For the map to render correctly, you have to add the Leaflet stylesheet to the Angular CLI global stylesheet configuration. To do this, add the following to <code>angular.json</code> under both the <code>"build"</code> and <code>"test"</code> sections:

<pre class="code">
{
  ...
  "styles": [
    "src/styles.css",
      <strong>"./node_modules/leaflet/dist/leaflet.scss"</strong>
    ],
  ...
}
</pre>

And, if you want markers to show up correctly on your maps, you need to configure Angular CLI to expose the Leaflet assets to your application. To do this, make the following additional changes to <code>angular.json</code> under both the <code>"build"</code> and <code>"test"</code> sections:

<pre class="code">
{
  ...
  "assets": [
    <strong>{
      "glob": "**/*",
      "input": "./node_modules/leaflet/dist/images",
      "output": "leaflet/"
    },</strong>
    "src/assets",
    "src/favicon.ico"
  ],
  ...
}
</pre>
 

<h4>Step 3: Create a Map!</h4>
Now that all that setup is out of the way, you can get to the fun part. The next step is to add a map to the application. First, replace the contents of <code>src/app/app.component.html</code> with a single div containing the leaflet directive:

<pre class="code">
<strong>&lt;div class="map"
     leaflet
     [leafletOptions]="options"&gt;
&lt;/div&gt;</strong>
</pre>

Next, define the component to go with the template. In order to create a map, you need to provide a center point and an initial zoom level. And, since the map is pretty boring without any base layers, go ahead and provide one of those too. In <code>src/app/app.component.ts</code>:

<pre class="code">
import { Component } from '@angular/core';
<strong>import { latLng, tileLayer } from 'leaflet';</strong>

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.scss']
})
export class AppComponent {
<strong>
  options = {
    layers: [
      tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
        attribution: '&amp;copy; OpenStreetMap contributors'
      })
    ],
    zoom: 7,
    center: latLng([ 46.879966, -121.726909 ])
  };</strong>

}
</pre>

The last thing you need to do to get this all working is to add some styles to make sure the map expands to fit the whole screen. It's actually pretty simple, but you need to modify two different stylesheets because some of the styles are local to the component and some are global to the application.

First, style the app component so it expands to fit its entire container by adding the following to <code>src/app/app.component.scss</code>:

<pre class="code">
<strong>
.map {
  height: 100%;
  padding: 0;
}
</strong>
</pre>

Second, add a global style to make the html and body elements full screen by modifying <code>src/styles.scss</code>:

<pre class="code">
/* You can add global styles to this file, and also import other style files */
<strong>
html, body {
  height: 100%;
  margin: 0;
  padding: 0;
}
</strong>
</pre>

At this point, you should be able to run the application. Launch it with the <code>ng serve</code> command. Then, navigate to <a href="http://localhost:4200">http://localhost:4200</a>. You should see a map. Exciting, right?

<div><img style="display: block; margin: auto; border: lightgray 1px solid;" src="https://user-images.githubusercontent.com/480701/179266188-a8ddbcfe-1069-4a22-9ef7-2c67f26d4950.png" alt="screenshot of a full screen Leaflet map running in an Angular application"/></div>


<h4>Step 4: Adding stuff to the map</h4>
Once you've got a map showing up in your application, you can start to do useful things with it. For this tutorial, you are going to display a popular Mt. Ranier climbing route on the map using a polyline and two markers. And, you're going to add a layers control so users can turn layers on and off and switch between map and satellite baselayers.

In <code>src/app/app.component.ts</code>, create the new layers and the layers control object:

<pre class="code">
import { Component } from '@angular/core';

import { <strong>icon,</strong> latLng, <strong>marker, polyline,</strong> tileLayer } from 'leaflet';</strong>

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {

<strong>
  // Define our base layers so we can reference them multiple times
  streetMaps = tileLayer('https://{s}.tile.openstreetmap.org/{z}/{x}/{y}.png', {
    detectRetina: true,
    attribution: '&amp;copy; &lt;a href="https://www.openstreetmap.org/copyright"&gt;OpenStreetMap&lt;/a&gt; contributors'
  });
  wMaps = tileLayer('http://maps.wikimedia.org/osm-intl/{z}/{x}/{y}.png', {
    detectRetina: true,
    attribution: '&amp;copy; &lt;a href="https://www.openstreetmap.org/copyright"&gt;OpenStreetMap&lt;/a&gt; contributors'
  });

  // Marker for the top of Mt. Ranier
  summit = marker([ 46.8523, -121.7603 ], {
    icon: icon({
      iconSize: [ 25, 41 ],
      iconAnchor: [ 13, 41 ],
      iconUrl: 'leaflet/marker-icon.png',
      shadowUrl: 'leaflet/marker-shadow.png'
    })
  });

  // Marker for the parking lot at the base of Mt. Ranier trails
  paradise = marker([ 46.78465227596462,-121.74141269177198 ], {
    icon: icon({
      iconSize: [ 25, 41 ],
      iconAnchor: [ 13, 41 ],
      iconUrl: 'leaflet/marker-icon.png',
      iconRetinaUrl: 'leaflet/marker-icon-2x.png',
      shadowUrl: 'leaflet/marker-shadow.png'
    })
  });

  // Path from paradise to summit - most points omitted from this example for brevity
  route = polyline([[ 46.78465227596462,-121.74141269177198 ],
    [ 46.80047278292477, -121.73470708541572 ],
    [ 46.815471360459924, -121.72521826811135 ],
    [ 46.8360239546746, -121.7323131300509 ],
    [ 46.844306448474526, -121.73327445052564 ],
    [ 46.84979408048093, -121.74325201660395 ],
    [ 46.853193528950214, -121.74823296256363 ],
    [ 46.85322881676257, -121.74843915738165 ],
    [ 46.85119913890958, -121.7519719619304 ],
    [ 46.85103829018772, -121.7542376741767 ],
    [ 46.85101557523012, -121.75431755371392 ],
    [ 46.85140013694763, -121.75727385096252 ],
    [ 46.8525277543813, -121.75995212048292 ],
    [ 46.85290292836726, -121.76049157977104 ],
    [ 46.8528160918504, -121.76042997278273 ]]);

  // Layers control object with our two base layers and the three overlay layers
  layersControl = {
    baseLayers: {
      'Street Maps': this.streetMaps,
      'Wikimedia Maps': this.wMaps
    },
    overlays: {
      'Mt. Rainier Summit': this.summit,
      'Mt. Rainier Paradise Start': this.paradise,
      'Mt. Rainier Climb Route': this.route
    }
  };
</strong>

  // Set the initial set of displayed layers (we could also use the leafletLayers input binding for this)
  options = {
    <strong>layers: [ this.streetMaps, this.route, this.summit, this.paradise ],</strong>
    zoom: 7,
    center: latLng([ 46.879966, -121.726909 ])
  };

}
</pre>

In <code>src/app/app.component.html</code>, add the binding for the layers control:

<pre class="code">
&lt;div class="map"
  leaflet
  [leafletOptions]="options"
  <strong>[leafletLayersControl]="layersControl"</strong>&gt;&lt;/div&gt;
</pre>

At this point, you should see a path and a couple of markers on the map.

<div><img style="display: block; margin: auto; border: lightgray 1px solid;" src="https://user-images.githubusercontent.com/480701/179266184-6b620131-2c7a-4aed-a026-406529b6ba7f.png" alt="screenshot of a full screen Leaflet map displaying markers and a polyline inside of an Angular application"/></div>

So, that's super awesome, and other than the boilerplate setup, it wasn't that difficult. But, what if you want to zoom and pan so that the user can actually see the route and the markers? It's actually pretty easy using the <code>fitBounds</code> function in leaflet. The next section demonstrates how.

<h4>Step 5: Working with the map</h4>
The ngx-leaflet plugin exposes some commonly used functionality (like <code>fitBounds</code>) through Angular input bindings. Alternatively, ngx-leaflet exposes a reference to the map instance using the <code>leafletMapReady</code> output binding. This way, you can do whatever you need to do to the map directly. Since the latter is more flexible, you should learn to use it first. All you need to do is define a callback function in <code>src/app/app.component.ts</code>:

<pre class="code">
import { Component } from '@angular/core';

import { icon, latLng, <strong>Map,</strong> marker, <strong>point,</strong> polyline, tileLayer } from 'leaflet';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.html',
  styleUrls: ['./app.component.css']
})
export class AppComponent {
  ...
<strong>
  onMapReady(map: Map) {
    map.fitBounds(this.route.getBounds(), {
      padding: point(24, 24),
      maxZoom: 12,
      animate: true
    });
  }
</strong>
}
</pre>

Next, add the <code>leafletMapReady</code> output binding to <code>src/app/app.component.html</code>:

<pre class="code">
&lt;div class="map"
     leaflet
     <strong>(leafletMapReady)="onMapReady($event)"</strong>
     [leafletOptions]="options"
     [leafletLayersControl]="layersControl"&gt;&lt;/div&gt;
</pre>

When the map is created, the ngx-leaflet directive calls <code>onMapReady</code> passing a reference to the map as an argument. The function used <code>map.fitBounds(...)</code> to zoom and center the map around a bounding box derived from the path. The result is a map that shows a popular climbing route from the Paradise parking area to the summit of Mt. Ranier.

<div><img style="display: block; margin: auto; border: lightgray 1px solid;" src="https://user-images.githubusercontent.com/480701/179266179-cfb5647e-64d4-471f-a7f4-9084cac88433.png" alt="screenshot of a full screen Leaflet map displaying markers and a polyline zoomed and centered on the polyline inside of an Angular application"/></div>

<h3>Learn More</h3>
This tutorial walked you through a lot of the basic functionality of the <code>@asymmetrik/ngx-leaflet</code> plugin. At Asymmetrik, we're working on more tutorials that show off some of the advanced functionality of ngx-leaflet, including how to extend the plugin, how to integrate with other bundling frameworks, and how to do some more advanced map interaction and configuration. In the interim, feel free to ask questions or report issues on the <a href="https://github.com/Asymmetrik/ngx-leaflet">ngx-leaflet Github project page</a>.

