World Population Tour

Vakhobdzhon Vakhobov

1. Question and Data
I began with a question: if you put countries in order from the fewest people to the most people and then visit them one at a time, where do you finish up and does that path shift as the years go by? Population lists usually come as a bar chart. That hides the map. I wanted to know if the biggest countries sit close together on the planet or spread apart and if the order moved between 1970 and 2022.
The data is the Kaggle World Population Dataset by Sourav Banerjee, stored as world_population.csv. It holds 234 rows (countries and territories) and 17 columns: country name, capital, continent, area, density, growth rate, share of the world total and population for eight snapshot years (1970, 1980, 1990, 2000, 2010, 2015, 2020, 2022). Nothing is missing. The country outlines come from the 110m world atlas.
Preparation included  using the same dataset we had to only change the eight "Year Population" columns into a table with one row per country per year (1,872 rows), then add each country's rank inside its year and its share of the world total. For the animation, the CSV is read in Observable and joined to the map by country name. The atlas and the CSV spell some names in ways (for example "Dem. Rep. Congo" versus "DR Congo", "Côte d'Ivoire" versus "Ivory Coast"). The 110m atlas also leaves out small islands and territories, so the globe tour covers fewer countries than the CSV holds. The Altair charts use all 234 rows.

2. The Insight
By 2022, seven countries (China, India, the United States, Indonesia, Pakistan, Nigeria and Brazil) hold half of the world's 7.97 billion people and five of the ten largest sit in Asia. The order has also shifted since 1970: Nigeria climbed from 12th to 6th, while Russia dropped from 4th to 9th, Japan from 6th to 11th and Germany from 8th to 19th. Africa's share of the world population rose from 9.9% to 17.9% across the span, while Europe's fell from 17.8% to 9.3%. Africa's population grew 3.9 times between 1970 and 2022; Europe's grew 1.13 times.

3. Static vs. Animated
What the static charts do well. The first representation as a chrolopleth map is great because we can clearly see everything, but most people will only look at the most known, leaving the rest only to be known by their people. There is also a filter for each of the eight years in the dataset. The Altair multiples (altair/static_charts.ipynb, Attempt 2) is the way I found to show rank swaps. The top 10 across the various decades shows the changes  in rankings. The continent share map (Attempt 3) shows where most of the population is located. If the insight only needed countries that changed it is best to use the regular charts and I do not think the animation beats it.
What the animation adds. The globe tour is built for something the static charts lose: geography and sequence. A bar chart or percentage has no map; a choropleth has a map. No order. Sure we could just make a regular map and have all the statistics shown in tooltips, but does that mean the viewer will traverse the small countries?  They will only look at the big ones, but this way we can learn geography as well, or at least gain a better understanding of where each country belongs and its relative size. In the tour, the globe spins to each country in ascending population order. It adds a sort of context to the numbers, we don’t just look at the population, but we traverse the Earth. We are able to look at a country and understand the amount of people that live there. We can see the route. The early stops are populations in the thousands or hundreds of thousands and the numbers in the info panel climb into the hundreds of millions as the tour nears its end. Switching the year resorts the tour and the viewer can see, for example, that Russia is visited later in the 1970 tour than in the 2022 tour..
The continent filter. The continent filter allows the tour to one continent so that we can look at more specific areas like for example, within Africa, where do you end up? Filtering to Africa and then to Europe and comparing them. We can go further and divide those continents into subgroups and traverse it from there.
My opinion. The animation is not better at every part of the insight. It is weaker in comparison because by the time the tour reaches China, the viewer doesn’t remember the population of  the previous countries. It is stronger at the "where in the world" and "in what order" parts. My claim is simple, we can use the animation as the better view and context for the data itself, and the static charts are the better view for strictly number based research. The best way is to use both.

4. Design Decisions
Encoding. The globe is an orthographic projection. All land is grey, the current country is red, borders are white and a blue arc draws the path from the previous country to the current one. The population and the country name are shown in a panel at the bottom, along with a counter (for example "85 / 170") so the viewer knows how far through the tour they are. Position on the globe is the spatial encoding; the order of visits carries population rank. I deliberately did not use colour for population, since order already does that job
Order. Countries are sorted ascending, so it builds toward the largest countries. 
Timing and easing. Each stop takes three seconds. Rotation uses spherical (versor) interpolation so the globe turns by the shortest path without wobbling. At three seconds per stop, a full tour of about 170 countries takes close to nine minutes, which is long, but we have a scrubber, allowing us to change to where we want.
Interactions. There are two dropdowns: the population year (which changes both the numbers and the visiting order) and the continent filter (which restricts the tour to one continent). Changing either one stops the current tour cleanly and starts a new one. The continent comes from the CSV rather than the map file, so it is attached to each country during the join. There is also a play/pause/restart and scrubber, each with their proper functions.
Key and object constancy. The globe is drawn using SVG elements and updated throughout the animation.  

5. Limitations
Length and control. A full tour is about nine minutes, without skipping. 
Memory load. Population is only shown as a number in the panel. Without a persistent chart, must use the scrubber.
Distortion and size. Orthographic maps distort areas near the edge, and a country's visual size on the globe has no relation to its population: small countries with large populations (Bangladesh, for example) look unimpressive, and huge empty countries (Russia, Canada) look dominant. A viewer could read the map size as important.
Missing countries. The 110m atlas omits many small countries and territories, and the CSV has some that the atlas names differently, so the tour does not include every row in the data. 
Snapshot data. There are only eight years, spaced unevenly (ten years apart, then five, then two). 
With more time I would add play/pause and a scrubber, convert the tour into an SVG version with a key function so that I can mark the visited countries persistently, and show a small running bar of cumulative world share beside the globe so that the "seven countries hold half" fact appears as the tour reaches the end.





6. References
Banerjee, S. World Population Dataset. Kaggle. https://www.kaggle.com/datasets/iamsouravbanerjee/world-population-dataset (check the license shown on the dataset page and record it here).
Bostock, M. Rotating Globe / Versor interpolation examples and the flight-globe example, D3 gallery on Observable: https://observablehq.com/@d3/gallery. The globe animation and Versor class are adapted from these
World Atlas TopoJSON (countries-110m.json), derived from Natural Earth: https://github.com/topojson/world-atlas
D3.js: https://d3js.org. Altair: https://altair-viz.github.io.



