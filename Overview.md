```@asymmetrik/ngx-leaflet``` is a compact and extensible library for integrating [Leaflet](http://leafletjs.com) maps into [Angular.io](https://angular.io) applications. In this article, we introduce it and some of its features.

Angular is a great framework for building single-page applications. As a company, we used Angular 1 frequently, so when Angular.io came out, we jumped right on it. However, finding existing components for third-party libraries like Leaflet was challenging. Since there wasn't a clear solution, we started our own open-source project for ngx-leaflet.

> ngx-leaflet allows external libraries to easily extend its functionality without having to modify or duplicate the core library

Leaflet has a huge library of third-party plugins, which include everything from drawing to heat maps to navigation aids. ngx-leaflet allows external libraries to easily extend functionality without having to modify or duplicate the core library. This is a core design principle of ours - doing things this way keeps the library small and focused while allowing others to develop at their own pace. Fortunately, Angular.io makes this really easy.

<h3>How to Get Started</h3>
We've published the library to <a href="https://www.npmjs.com/package/@asymmetrik/ngx-leaflet">npm under the name @asymmetrik/ngx-leaflet</a>. The best way to get started is to check out the <a href="https://github.com/Asymmetrik/ngx-leaflet">Github page</a>, where you can read the docs, request help, or submit issues. In addition, you can clone the Git repo and run the demo to see it in action and play around with several examples. Just follow these instructions (now updated for @asymmetrik/ngx-leaflet v4.x):

<div class="blog-list">
<h4>Prerequisites</h4>
<ul>
<li><em><b>Install Git:</b></em> Installation instructions <a href="https://git-scm.com/book/en/v2/Getting-Started-Installing-Git">here</a>.</li>
<li><em><b>Install Yarn:</b></em> Because it's faster, we use Yarn in place of npm. You should too. Follow these <a href="https://yarnpkg.com/en/docs/install">instructions</a> to install it.</li>
</ul>
</div>

Once you're good with the prerequisites, clone the repo and run the demo app:
<pre class="code">
# Clone the Repository
$ git clone git@github.com:Asymmetrik/ngx-leaflet.git

# Install the dependencies
$ cd ngx-leaflet
$ yarn install

# Run the tutorial application
$ npm run demo
</pre>

At this point, you should be able to go to <a href="http://localhost:9000/src/demo/">http://localhost:9000/src/demo/</a> to see a demo of the basic functionality of the library. This includes adding custom layers, markers, layer controls, controlling zoom and center position, and using structural directives to control layer visibility. Below is a screenshot of one of the examples from the demo.

<img src="https://asymmetrik.com/wp-content/uploads/2017/10/ngx-leaflet-demo.png" alt="screenshot of the ngx-leaflet demo application"/>


<h3>Check out the other extensions...</h3>
In addition to the core library, there are several projects that extend ngx-leaflet to integrate other third-party Leaflet libraries. At the time of writing, these include:


<h4>Leaflet.markercluster</h4>
You can find @asymmetrik/ngx-leaflet-markerclusters on <a href="https://github.com/Asymmetrik/ngx-leaflet-markercluster">Github</a> and <a href="https://www.npmjs.com/package/@asymmetrik/ngx-leaflet-markercluster">npm</a>. This project extends ngx-leaflet to add support for <a href="https://github.com/Leaflet/Leaflet.markercluster">Leaflet.markercluster</a>. The screenshot below shows the plugin in use with ngx-leaflet.

<img src="https://asymmetrik.com/wp-content/uploads/2017/10/ngx-markercluster.png" alt="screenshot of the ngx-leaflet-markercluster demo application"/>


<h4>Leaflet.draw</h4>
You can find @asymmetrik/ngx-leaflet-draw on <a href="https://github.com/Asymmetrik/ngx-leaflet-draw">Github</a> and <a href="https://www.npmjs.com/package/@asymmetrik/ngx-leaflet-draw">npm</a>. This project extends ngx-leaflet to add support for <a href="https://github.com/Leaflet/Leaflet.draw">Leaflet.draw</a>. The following screenshot shows the plugin in use with ngx-leaflet.

<img src="https://asymmetrik.com/wp-content/uploads/2017/10/ngx-leaflet-draw.png" alt="screenshot of the ngx-leaflet-draw demo application"/>


<h4>Leaflet D3 Hexbins and Pings</h4>
You can find @asymmetrik/ngx-leaflet-d3 on <a href="https://github.com/Asymmetrik/leaflet-d3">Github</a> and <a href="https://www.npmjs.com/package/@asymmetrik/leaflet-d3">npm</a>. This project extends ngx-leaflet to add support for <a href="https://github.com/Asymmetrik/leaflet-d3">leaflet-d3</a>, which provides support for d3-hexbin layers and animated map pings. Finally, the screenshot below shows the plugin in use with ngx-leaflet.

<img src="https://asymmetrik.com/wp-content/uploads/2017/10/ngx-leaflet-d3.png" alt="screenshot of the ngx-leaflet-d3 demo application"/>


<h3>Want more?</h3>
If you want to get started, you can check out <a href="https://asymmetrik.com/ngx-leaflet-tutorial-angular-cli/">our first tutorial</a> on using ngx-leaflet in Angular CLI projects. In the coming months, we'll be writing more tutorials on ngx-leaflet and its extensions. Watch this <a href="https://asymmetrik.com/blog">blog</a> for updates. As always, reach out to us if you want to know more about <a href="https://asymmetrik.com">who we are</a>, what we do, and the <a href="https://asymmetrik.com/careers">opportunities</a> we can provide.
