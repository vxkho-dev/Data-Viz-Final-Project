Project Proposal: World Population Tour
Overview
Title: World Population Tour
Vakhobdzhon Vakhobov

Objective: Show where the world's people live by touring every country on a globe from east to most populated, and show how that changed between 1970 and 2022.
Importance: For me geography is important, and I really liked this form of animation from the d3 gallery. I thought of a way to utilize both geography and this animation, to make a meaningful project.

The Insight
Hypothesis: The countries at the end of the tour (the most populated) will be heavily concentrated in Asia, and the order will shift between 1970 and 2022: African countries such as Nigeria will climb the ranking while European countries such as Russia and Germany slide.
Why animation: Order and timing (the tour visits countries in rank order, and switching the year re-sorts it), combined with connecting views (a ranked list becomes a route over a map). Rate of change is a secondary strength: the population figure leaps as the tour approaches the biggest countries.
Why not static: A bar chart ranks countries but has no geography, and a choropleth has geography but no interaction and most smaller countries get ignored. Faceted small multiples show every year at once, but a viewer must hunt for one country across panels. The animation holds the map fixed and shows the order.

Prior Work
Building on the D3 gallery's rotating-globe and Versor-interpolation examples and the flight-globe example from Lecture 19 (https://observablehq.com/@d3/gallery). What changes: instead of just traversing countries, the globe traverses between countries in ascending population order; I add a year selector that re-sorts the tour, a continent filter, and an info panel with population and a progress counter. As well as play, pause, and scrubber

Data
Data source: Kaggle, World Population Dataset by Sourav Banerjee, https://www.kaggle.com/datasets/iamsouravbanerjee/world-population-dataset. The dataset's license is listed as Other (specified in description) in available dataset metadata. The exact reuse terms should be checked in the Kaggle dataset description before redistribution. Country outlines come from countries-110m.json, provided by world-atlas and based on Natural Earth data, which is in the public domain.
Data volume: The population CSV file is approximately 29 KB and contains 234 country and territory records with 17 columns. The countries-110m.json geographic file is approximately 108 KB. Together, the datasets require approximately 137 KB of storage.
Data richness: The population dataset includes country or territory name, three-letter country code, capital, continent, area, population density, growth rate, world population share, and historical population figures for 1970, 1980, 1990, 2000, 2010, 2015, 2020, and 2022. Missing values are checked during data preparation.
Animation driver: The animation is driven by countries sorted according to their population for the selected year. Changing the year updates the population ranking and changes the order of the country tour. The continent filter limits the countries included in the animation.
Size plan: The CSV is approximately 29 KB, while the geographic atlas file is approximately 108 KB. Since both files are relatively small, no aggregation or additional data reduction is necessary.

