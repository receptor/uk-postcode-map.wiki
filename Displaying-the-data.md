### 1. Display the Map.

Using the "Displaying Boundaries" section of the [tutorial](http://bost.ocks.org/mike/map/) as a base, we can quickly create a HTML page to display our postcode areas:
```
<!DOCTYPE html>
<meta charset="utf-8">
<style>

.feature {
  fill: #777;
}

</style>
<body>
<script src="http://d3js.org/d3.v3.min.js"></script>
<script src="http://d3js.org/topojson.v1.min.js"></script>
</head>
<script>

var width = 960,
    height = 1160;

var projection = d3.geo.albers()
    .center([0, 55.4])
    .rotate([4.4, 0])
    .parallels([50, 60])
    .scale(1200 * 5)
    .translate([width / 2, height / 2]);

var path = d3.geo.path()
    .projection(projection);

var svg = d3.select("body").append("svg")
    .attr("width", width)
    .attr("height", height);

d3.json("data/uk-postcode-area.json", function(error, uk) {
  svg.selectAll(".subunit")
      .data(topojson.feature(uk, uk.objects['uk-postcode-area']).features)
    .enter().append("path")
      .attr("class", "feature")
      .attr("d", path);
});

</script>
</body>
</html>
```

### 2. Add mesh
Add  boundary detection using a topojson mesh:
```
  svg.append("path")
      .datum(topojson.mesh(uk, uk.objects['uk-postcode-area'], function(a, b) { return a !== b; }))
      .attr("class", "mesh")
      .attr("d", path);      
```

With a bit of CSS :
```
.mesh {
  fill: none;
  stroke: #fff;
  stroke-width: .5px;
  stroke-linejoin: round;
}
```

Which gives us something like this:

![](uk-postcode-area-step-2.gif)

### 3. Add hints

Before adding colour, let's get the postcode area to display when hovering over it (the .append("svg:title") & subsequent lines below):

```
d3.json("data/uk-postcode-area.json", function(error, uk) {
  svg.selectAll(".postcode_area")
      .data(topojson.feature(uk, uk.objects['uk-postcode-area']).features)
    .enter().append("path")
      .attr("class", "postcode_area")
      .attr("d", path)
      .append("svg:title")
            .attr("transform", function (d) { return "translate(" + path.centroid(d) + ")"; })
            .attr("dy", ".35em")
            .text(function (d) { return d.id; });
```

### 4. Adding Colour

Let's assume that we've already obtained a JavaScript associative array called "areadata" that holds the values we need to represent for each postcode - we can use D3 to create a function that will map each value to a colour like this:

```
var color = d3.scale.quantize().range([
                "rgb(198,219,239)",
                "rgb(158,202,225)",
                "rgb(107,174,214)",
                "rgb(66,146,198)",
                "rgb(33,113,181)",
                "rgb(8,81,156)",
                "rgb(8,48,107)"]);

  color.domain(d3.extent(_.toArray(areadata)));
```

Note, the RGB values are a nice range of blues from [learning-d3-part-7-choropleth-maps](http://synthesis.sbecker.net/articles/2012/07/18/learning-d3-part-7-choropleth-maps). Also, we're using the underscore.js library here to flatten-out our data into an array so D3 can use it.

Now we just need to pass the value in the color function for each postcode (the .style("fill".. section below)

```
svg.selectAll(".postcode_area")
      .data(topojson.feature(uk, uk.objects['uk-postcode-area']).features)
    .enter().append("path")
      .attr("class", "postcode_area")
      .attr("d", path)
      .style("fill", function(d) {
                        var value = areadata[d.id];

                        if (value) {
                                return color(value);
                        } else {
                                return "#AAA";
                        }
           })
```


In the absense of any real data, let's generate some test data based purely on the first character of the postcode:

```
var areas=["AB", "AL", "B", "BA", "BB", "BD", "BH", "BL", "BN", "BR", "BS", "BT", "CA", "CB", "CF", "CH", "CM", "CO", "CR", "CT", "CV", "CW", "DA", "DD", "DE", "DG", "DH", "DL", "DN", "DT", "DY", "E", "EC", "EH", "EN", "EX", "FK", "FY", "G", "GL", "GU", "HA", "HD", "HG", "HP", "HR", "HS", "HU", "HX", "IG", "IP", "IV", "KA", "KT", "KW", "KY", "L", "LA", "LD", "LE", "LL", "LN", "LS", "LU", "M", "ME", "MK", "ML", "N", "NE", "NG", "NN", "NP", "NR", "NW", "OL", "OX", "PA", "PE", "PH", "PL", "PO", "PR", "RG", "RH", "RM", "S", "SA", "SE", "SG", "SK", "SL", "SM", "SN", "SO", "SP", "SR", "SS", "ST", "SW", "SY", "TA", "TD", "TF", "TN", "TQ", "TR", "TS", "TW", "UB", "W", "WA", "WC", "WD", "WF", "WN", "WR", "WS", "WV", "YO", "ZE"];

var areadata={};

_.each(areas, function(a) {
  areadata[a]=a.charCodeAt(0);
});
```


We can now see those character values, represented as colours on our choropleth:

![](uk-postcode-area-step-4.gif)

We're not going to win a [information is beautiful award](http://www.informationisbeautifulawards.com/), but it's much better than a table.
