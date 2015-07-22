<script type="text/javascript">
            var gaJsHost = (("https:" == document.location.protocol) ? "https://ssl." : "http://www.");
            document.write(unescape("%3Cscript src='" + gaJsHost + "google-analytics.com/ga.js' type='text/javascript'%3E%3C/script%3E"));
          </script>
          <script type="text/javascript">
            try {
              var pageTracker = _gat._getTracker("UA-8249107-3");
            pageTracker._trackPageview();
            } catch(err) {}
          </script>

JSCity is an implementation of the [Code City](http://www.inf.usi.ch/phd/wettel/codecity.html) metaphor for visualizing source code. We adapted and implemented this metaphor for JavaScript, using the 
[three.js](http://threejs.org/) 3D library.

JSCity represents a JavaScript program as a _city_; folders are _districts_ and files are _sub-districts_; the _buildings_ are functions; inner functions are represented as buildings on the top of their nested function/building. 

The Number Of Lines of Source (LOC) represents the height of the buildings/functions; the Number Of Variables (NOV) in a function correlates to the building's base size. Blue buildings denote named functions; green buildings are anonymous functions.

### Examples###

See and navigate by a list of cities for popular JavaScript software. 
 
### Small Cities (load in seconds; use mouse scroll to zoom in/out)

<table>
<tr valign="top">
<td width="25%" align="center">algorithmsjs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=3 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/algorithmsjs.png></a></td>	
<td width="25%" align="center">backbone<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=5 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/backbone.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">bootstrap<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=6 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/bootstrap.png></a></td>	
<td width="25%" align="center">bower<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=7 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/bower.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">chartjs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=8 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/chartjs.png></a></td>	
<td width="25%" align="center">clumsybird<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=9 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/clumsybird.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">threejs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=41 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/threejs.png></a></td>	
<td width="25%" align="center">deckjs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=11 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/deckjs.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">express<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=12 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/express.png></a></td>	
<td width="25%" align="center">florajs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=13 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/florajs.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">ghost<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=14 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/ghost.png></a></td>	
<td width="25%" align="center">grunt<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=15 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/grunt.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">gulp<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=16 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/gulp.png></a></td>	
<td width="25%" align="center">impressjs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=18 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/impressjs.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">ionic<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=19 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/ionic.png></a></td>	
<td width="25%" align="center">isomer<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=20 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/isomer.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">jade<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=21 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/jade.png></a></td>	
<td width="25%" align="center">jasmine<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=22 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/jasmine.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">jquery<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=23 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/jquery.png></a></td>	
<td width="25%" align="center">jqueryfileupload<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=24 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/jqueryfileupload.png></a></td>	
</tr>
</tr>
</table>

### Medium and Large Cities (may take minutes to load; use mouse scroll to zoom in/out)

<table>
<tr valign="top">
<td width="25%" align="center">leaflet<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=25 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/leaflet.png></a></td>	
<td width="25%" align="center">less<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=26 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/less.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">soket.io<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=40 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/soket.io.png></a></td>	
<td width="25%" align="center">mootools<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=28 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/mootools.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">mustache<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=29 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/mustache.png></a></td>	
<td width="25%" align="center">paperjs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=30 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/paperjs.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">parallax<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=31 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/parallax.png></a></td>	
<td width="25%" align="center">pdfjs<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=32 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/pdfjs.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">pixi<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=33 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/pixi.png></a></td>	
<td width="25%" align="center">react<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=34 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/react.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">respond<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=35 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/respond.png></a></td>	
<td width="25%" align="center">reveal<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=36 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/reveal.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">select2<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=37 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/select2.png></a></td>	
<td width="25%" align="center">semanticui<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=38 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/semanticui.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">slick<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=39 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/slick.png></a></td>	
<td width="25%" align="center">ace<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=2 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/ace.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center">angular<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=4 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/angular.png></a></td>	
<td width="25%" align="center">modernizr<br><a href=http://aserg-ufmg.github.io/JSCity/index.html?id=17 target="_blank"><img width="250"  src=https://github.com/malilovick/jscity/blob/master/img/thumb/modernizr.png></a></td>	
</tr><tr valign="top">
<td width="25%" align="center"></td>	
<td width="25%" align="center"></td>	
</tr>
</table>