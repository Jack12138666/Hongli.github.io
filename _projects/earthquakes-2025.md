---
name: Where the Ground Shook in 2025
tools: [Python, Altair, Vega-Lite]
image: assets/pngs/earthquakes_2025.png
description: An interactive look at all 8,559 earthquakes of magnitude 4.5 or larger recorded around the world in 2025.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

<!-- The charts were saved by Altair 5 (Vega-Lite 5.8 specs), newer than the template's bundled
     vega-lite 5.1.0, so they are drawn with these current versions. The custom_js files load
     after the page content and do not affect these charts. -->
<script src="https://cdn.jsdelivr.net/npm/vega@5"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-lite@5.20.1"></script>
<script src="https://cdn.jsdelivr.net/npm/vega-embed@6"></script>

# Where the Ground Shook in 2025

**By Hongli Peng** · Final Project, Part 3

<div class="left">
{% include elements/button.html link="https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/usgs_2025_m45.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/Final_Project_Part3.ipynb" text="The Analysis" %}
</div>

## The planet never sits still

Think about the last hour. Chances are, somewhere on Earth the ground shook hard enough for people nearby to feel it. In 2025, scientists at the U.S. Geological Survey (USGS) counted **8,559 earthquakes of magnitude 4.5 or larger**. That is about **one earthquake every hour, every day, all year**.

You probably heard about only one or two of them. Most struck under the ocean or far from any town. But hidden in this list is one of the strongest earthquakes ever measured. And here is a surprise: the strongest earthquake of the year was not the deadliest one.

Before you dive in, here is the one idea you need to know. An earthquake's **magnitude** tells you how much energy it releases. The scale grows very fast: each step of 1 means about **32 times more energy**. So a magnitude 7 earthquake is not "a bit stronger" than a magnitude 5. It releases about **1,000 times more energy**. The smallest earthquakes on this page (magnitude 4.5) rattle windows. From about magnitude 6 and up, they can knock down buildings if they hit near where people live.

## See all 8,559 earthquakes for yourself

<div id="vis-dashboard" style="width: 100%; overflow-x: auto;"></div>

**How to play with it.** Every dot is one earthquake. Bigger dots are stronger, and darker dots started deeper underground. Point at any dot to see where and when it happened. The charts under the map work together with it:

- **Drag across "How strong"** to keep only some magnitudes. Try dragging from 6 to 9 and watch the map empty out. Big earthquakes are rare!
- **Click a region** in "Where" to see only that place (hold shift to pick more than one).
- **Drag across "When"** to pick some days.
- **Double-click** a chart to clear what you picked in it. The counter at the top tells you how many earthquakes you are looking at.

**Now find the tallest spike on the timeline, at the end of July.** That spike is what came after the ground broke under Russia's Kamchatka Peninsula. Late on July 29, 2025 (UTC), a **magnitude 8.8 earthquake** struck under the sea there. It is tied for the sixth-largest earthquake ever recorded by instruments (Schmidt, 2025). And it did not end there. The rock around the break kept shaking for months in a storm of smaller "aftershocks". On July 30 alone, there were **422 earthquakes**, about 18 times a normal day. A magnitude 7.8 hit the same area again on September 18. This one event is the reason Russia tops the "Where" chart: about 1,600 of Russia's 1,868 earthquakes in 2025 came from this sequence.

## Why earthquakes follow lines

<div id="vis-plates" style="width: 100%; overflow-x: auto;"></div>

*Contextual visualization 1. Created by me (Hongli Peng) with Altair; the code is in [my analysis notebook](https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/Final_Project_Part3.ipynb). Plate boundaries: Bird (2003), GeoJSON version by Ahlenius (n.d.). Earthquakes: U.S. Geological Survey (n.d.).*

Look closely and you will see the dots are not scattered randomly. They draw thin lines across the globe, almost like cracks in an eggshell. That is because, in a way, they are.

Earth's outer shell is broken into giant pieces called **tectonic plates**. They move a few centimeters every year, about as fast as your fingernails grow. Where two plates meet, they get stuck against each other. Pressure builds up for years, and then the rock suddenly snaps. That snap is an earthquake. The black lines on the map are the edges of the plates, and nearly every dot sits on or close to one.

The busiest line of all circles the Pacific Ocean. It is called the **"Ring of Fire"**, and it runs past Japan, Indonesia, the Philippines, Alaska and the west coast of South America.

Depth matters too. Most earthquakes (81%) start less than 70 km underground. The darkest dots are different: they happen where one plate slides down underneath another and sinks deep into the Earth, sometimes more than 600 km down. Two-thirds of the year's very deep earthquakes (deeper than 300 km) happened under Fiji and Tonga in the South Pacific. The good news is that their shaking has to travel a long way up, so deep earthquakes usually do much less damage than shallow ones of the same size.

## Big ones are rare, but they keep coming

<div id="vis-gr" style="width: 100%; overflow-x: auto;"></div>

*Contextual visualization 2. Created by me (Hongli Peng) with Altair from the USGS data; the code is in [my analysis notebook](https://github.com/Jack12138666/jack12138666.github.io/blob/main/python_notebooks/Final_Project_Part3.ipynb). The pattern it shows was first described by Gutenberg and Richter (1944).*

Here is a pattern so steady that scientists use it to plan for the future. In 2025 there were:

- **2,129** earthquakes of magnitude 5 or more,
- **145** of magnitude 6 or more,
- **16** of magnitude 7 or more,
- and just **one** of magnitude 8 or more.

With every step up in magnitude, earthquakes get about **ten times rarer**. The chart's up-and-down axis grows in steps of ten (each gridline is 10 times the one below), so this steady drop turns into an almost straight line. It is called the **Gutenberg-Richter law**, after the two scientists who described it (Gutenberg & Richter, 1944). Because the line is so reliable, seismologists can use the many small earthquakes in a region to estimate how often a big, dangerous one should come.

## Strength is not the same as harm

So which earthquake of 2025 was the worst? Not the biggest one.

The magnitude 8.8 Kamchatka earthquake struck under the sea, off a coast where few people live, and no deaths were reported (Schmidt, 2025). Compare it with the **magnitude 7.7 earthquake in Myanmar** on March 28. The Kamchatka earthquake released about 45 times more energy. But the Myanmar earthquake started close to the surface and struck on land, about 19 km from Mandalay, the country's second-largest city. It killed **3,768 people** and injured more than 5,000 (ReliefWeb, 2025).

Same planet, same year, two very different stories. The difference was not only how strong the earthquake was. It was **where** it struck, **how deep** it started, and **who and what** stood above it.

## Conclusion: what to take away

If you remember just a few things from this page, make it these:

1. **Earthquakes are normal.** About one earthquake big enough to feel happens somewhere on Earth every hour. In 2025 there were 8,559 of them.
2. **They are predictable in place, not in time.** Almost all of them happen along the edges of tectonic plates, so we know *where* the danger is, even if no one can say *when* the next big one comes.
3. **Big ones are rare, but rare is not never.** Each step up in magnitude makes earthquakes about ten times rarer, yet 2025 still had one magnitude 8.
4. **Magnitude is not the whole story.** A huge earthquake far from people can do less harm than a smaller one under a city. What decides the cost is location, depth and how well buildings are made.

The hopeful part of this data is that **earthquake risk is a map we can read**. Places where the plate lines run through crowded cities are exactly where strong building rules and good preparation save the most lives. If you live in or travel to one of those places, it is worth knowing the basic safety rule, **Drop, Cover, and Hold On**: drop to your hands and knees, cover your head and neck (under a sturdy table if you can), and hold on until the shaking stops (Great ShakeOut Earthquake Drills, n.d.).

Next time you hear about an earthquake in the news, you will know where to look on the map, and why it happened there. And if you want to keep exploring, you can watch new earthquakes appear on the [USGS Latest Earthquakes map](https://earthquake.usgs.gov/earthquakes/map/) as they are recorded.

## About the charts

A few short notes on how the charts were made, and why, for curious readers:

- **Maps.** Where an earthquake happens is the heart of this story, so the earthquakes are drawn on a world map. The maps use the "Equal Earth" projection, which shows every region at its true relative size. (The usual Mercator world map makes places near the poles look much bigger than they are.)
- **Colors.** Depth has a natural order (shallow, intermediate, deep), so it uses an ordered color scale from light orange to dark brown: the deeper the earthquake, the darker the dot. The same colors are used on both maps. The bars are one plain blue because their color carries no extra meaning; in the "Where" chart, gray shows the regions you did not pick.
- **"How strong."** A histogram (bars over a range of numbers) is the usual way to show how values are spread out. It has one non-standard choice: its up-and-down axis uses a "log scale", where each gridline is 10 times the one below. On a normal axis, the roughly 2,200 earthquakes of magnitude 4.5 would tower over everything, and the bars for the 16 earthquakes of magnitude 7 or more would be too small to see.
- **"Where."** Regions are categories, not numbers, so they get a bar chart, sorted from most to fewest earthquakes, with smaller regions grouped as "Other" at the bottom.
- **"When."** Each bar is one day's count. Bars work better than a line here because every day is a separate total, and bars make single-day spikes, like July 30, jump out.
- **Gutenberg-Richter chart.** This chart uses the same non-standard log scale, because it turns the "ten times rarer per step" pattern into a straight line that is easy to see. The dashed gray line is the best-fitting straight line.

## Data and sources

- U.S. Geological Survey. (n.d.). *ANSS Comprehensive Earthquake Catalog (ComCat): Earthquakes of magnitude 4.5 and larger, January 1 to December 31, 2025* [Data set]. Retrieved from [https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2026-01-01&minmagnitude=4.5&orderby=time-asc](https://earthquake.usgs.gov/fdsnws/event/1/query?format=csv&starttime=2025-01-01&endtime=2026-01-01&minmagnitude=4.5&orderby=time-asc)
- Bird, P. (2003). An updated digital model of plate boundaries. *Geochemistry, Geophysics, Geosystems, 4*(3), 1027. [https://doi.org/10.1029/2001GC000252](https://doi.org/10.1029/2001GC000252)
- Ahlenius, H. (n.d.). *Tectonic plates: Bird (2003) plate boundaries in GIS formats* [Data set; Open Data Commons Attribution License]. GitHub. [https://github.com/fraxen/tectonicplates](https://github.com/fraxen/tectonicplates)
- Great ShakeOut Earthquake Drills. (n.d.). *Drop, Cover, and Hold On*. [https://shakeout.org/dropcoverholdon](https://shakeout.org/dropcoverholdon)
- Gutenberg, B., & Richter, C. F. (1944). Frequency of earthquakes in California. *Bulletin of the Seismological Society of America, 34*(4), 185–188.
- ReliefWeb. (2025). *Myanmar: Earthquake - Mar 2025* (death and injury figures from the AHA Centre, as of July 2, 2025). [https://reliefweb.int/disaster/eq-2025-000043-mmr](https://reliefweb.int/disaster/eq-2025-000043-mmr)
- Schmidt, J. (2025, July 30). Magnitude 8.8 earthquake strikes western Pacific. *Eos*. [https://eos.org/research-and-developments/magnitude-8-8-earthquake-strikes-western-pacific](https://eos.org/research-and-developments/magnitude-8-8-earthquake-strikes-western-pacific)
- World basemap: *world-110m* from the Vega datasets collection (based on Natural Earth data). [https://github.com/vega/vega-datasets](https://github.com/vega/vega-datasets)

<script>
  var opts = {actions: false};
  vegaEmbed("#vis-dashboard", "{{ site.baseurl }}/assets/json/quake_dashboard.json", opts).catch(console.error);
  vegaEmbed("#vis-plates", "{{ site.baseurl }}/assets/json/plates_map.json", opts).catch(console.error);
  vegaEmbed("#vis-gr", "{{ site.baseurl }}/assets/json/gutenberg_richter.json", opts).catch(console.error);
</script>
