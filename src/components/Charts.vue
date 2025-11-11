<template>
  <label>
    Bundling strength:
    <input id="bundling" type="range" min="0" max="1" step="0.05" value="0.7">
    <span id="bundling-value">0.7</span>
  </label>
  <div ref="chart"></div>
  <hr>
  <div ref="chart1"></div>
</template>

 <style>
    .tooltip {
      position: absolute;
      background: rgba(255, 255, 255, 0.95);
      border: 1px solid #999;
      border-radius: 6px;
      padding: 6px 10px;
      font: 12px sans-serif;
      pointer-events: none;
      box-shadow: 0px 2px 4px rgba(0,0,0,0.3);
    }
  </style>

<script setup>
import { ref, onMounted, watch } from "vue";
import * as d3 from "d3";

const chart = ref(null);
const chart1 = ref(null);
const data = ref([])

// Example data
const dataset = [5, 10, 20, 25, 30];

onMounted(async() => {
  // If your CSV is inside /public folder, e.g. /public/data.csv
  const csvData = await d3.csv('/auto_merged_v4.csv')
  drawChart(csvData);
  drawChart1(csvData)
});

function drawChart(data) {

  // Dimensions to show (skip the categorical one for now)
  const dimensions = ["bore",	"stroke",	"compression-ratio",	"horsepower",	"peak-rpm",	"city-mpg",	"highway-mpg",	"price"];

  data.forEach(d => {
    dimensions.forEach(dim => {
      const v = +d[dim];
      d[dim] = Number.isFinite(v) ? v : null; // or undefined
    });
  });

  const margin = { top: 30, right: 20, bottom: 10, left: 20 };
  const width = 800 - margin.left - margin.right;
  const height = 400 - margin.top - margin.bottom;

  const svg = d3.select(chart.value)
    .append("svg")
    .attr("width", width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom);

  const g = svg.append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);

  // Tooltip
  const tooltip = d3.select("body").append("div")
    .attr("class", "tooltip")
    .style("opacity", 0);

  // X scale: one position per dimension
  const x = d3.scalePoint()
    .domain(dimensions)
    .range([0, width])
    .padding(0.5);

  // Y scales: one per dimension
  const y = {};
  dimensions.forEach(dim => {
    y[dim] = d3.scaleLinear()
      .domain(d3.extent(data, d => d[dim]))  // min/max of that column
      .nice()
      .range([height, 0]);
  });
  for(var k in y){
    console.log(y[k].domain())
  }

  // Compute category means per dimension
  const speciesMeans = {}; // {species: {dim: mean}}
  const speciesGroups = d3.group(data, d => d["engine-type"]);

  speciesGroups.forEach((rows, species) => {
    speciesMeans[species] = {};
    dimensions.forEach(dim => {
      speciesMeans[species][dim] = d3.mean(rows, r => r[dim]);
    });
  });

  // Bundling strength (0 = no bundling, 1 = full to cluster mean)
  let bundlingStrength = +d3.select("#bundling").property("value");

  const line = d3.line()
    .curve(d3.curveCatmullRom.alpha(0.5)); // smooth curves

  function bundledY(dim, d) {
    const yVal = y[dim](d[dim]);
    const yMean = y[dim](speciesMeans[d["engine-type"]][dim]);
    return (1 - bundlingStrength) * yVal + bundlingStrength * yMean;
  }

  function path(d) {
    return line(dimensions.map(dim => [x(dim), bundledY(dim, d)]));
  }

  // 1️⃣ Extract all unique engine types
  const engineTypes = Array.from(new Set(data.map(d => d["engine-type"])));

  // 2️⃣ Create an ordinal color scale
  const color = d3.scaleOrdinal()
    .domain(engineTypes)
    .range(d3.schemeTableau10); // or any palette you like (schemeCategory10, schemeSet2, etc.)


  // Draw foreground lines
  const foreground = g.append("g")
    .attr("fill", "none")
    .attr("stroke-width", 1.2)
    .attr("stroke-opacity", 0.6)
    .selectAll("path")
    .data(data)
    .join("path")
    .attr("d", path)
    .attr("stroke", d => color(d["engine-type"]))
    .on("mouseover", function(event, d) {
        d3.selectAll("path").attr("stroke-opacity", 0.1);
        d3.select(this)
          .attr("stroke-opacity", 1)
          .attr("stroke-width", 3);

        tooltip.transition().duration(100).style("opacity", 1);
        tooltip.html(`
          <b>${d["make"]}-${d["body-style"]}-${d["engine-type"]}</b><br>
          ${dimensions.map(dim => `${dim}: ${d[dim]}`).join("<br>")}
        `)
        .style("left", (event.pageX + 12) + "px")
        .style("top", (event.pageY - 20) + "px");
      })
      .on("mousemove", (event) => {
        tooltip.style("left", (event.pageX + 12) + "px")
               .style("top", (event.pageY - 20) + "px");
      })
      .on("mouseout", function() {
        d3.selectAll("path")
          .attr("stroke-opacity", 0.6)
          .attr("stroke-width", 1.2);
        tooltip.transition().duration(200).style("opacity", 0);
    });

  // Axes
  const dimension = g.selectAll(".dimension")
    .data(dimensions)
    .join("g")
    .attr("class", "dimension")
    .attr("transform", d => `translate(${x(d)},0)`);

  dimension.each(function(dim) {
    d3.select(this).call(d3.axisLeft(y[dim]));
  });

  dimension.append("text")
    .attr("y", -9)
    .attr("text-anchor", "middle")
    .attr("font-weight", "bold")
    .attr("font-size", 13)
    .attr("fill", "#333")
    .text(d => d);

  // Slider interaction
  d3.select("#bundling").on("input", function() {
    bundlingStrength = +this.value;
    d3.select("#bundling-value").text(bundlingStrength.toFixed(2));

    foreground.attr("d", path); // recompute line paths
  });

  svg.property("value", [])


}

function drawChart1(data){

  // The dimensions (order = order of axes)
  const dimensions = ["fuel-type",	"aspiration",	"num-of-doors",	"body-style",	"drive-wheels",	"engine-location"];

  const margin = { top: 40, right: 40, bottom: 20, left: 40 };
  const width  = 800 - margin.left - margin.right;
  const height = 400 - margin.top - margin.bottom;

  const svg = d3.select(chart1.value)
    .append("svg")
    .attr("width",  width + margin.left + margin.right)
    .attr("height", height + margin.top + margin.bottom);

  const g = svg.append("g")
    .attr("transform", `translate(${margin.left},${margin.top})`);

  // X positions for each dimension
  const x = d3.scalePoint()
    .domain(dimensions)
    .range([0, width])
    .padding(0.5);

  // --- 1. Category stacks per dimension -------------------------------
  // catCounts[dim] = Map(category -> count)
  const catCounts = {};
  const totals = {};

  dimensions.forEach(dim => {
    const m = d3.rollup(
      data,
      v => v.length,
      d => d[dim]
    );
    catCounts[dim] = m;
    totals[dim] = d3.sum(m.values());
  });

  // Y scales are in "count" space; later we map them to pixels
  const yCountScale = {};
  dimensions.forEach(dim => {
    yCountScale[dim] = d3.scaleLinear()
      .domain([0, totals[dim]])
      .range([0, height]);
  });

  // For each dim, compute vertical intervals for each category (stacked)
  // catLayout[dim][cat] = {start: countStart, end: countEnd}
  const catLayout = {};
  dimensions.forEach(dim => {
    const entries = Array.from(catCounts[dim].entries());
    // Keep a stable order (alphabetical); change if you want manual ordering
    entries.sort((a, b) => d3.ascending(a[0], b[0]));

    let offset = 0;
    const layout = {};
    for (const [cat, value] of entries) {
      layout[cat] = { start: offset, end: offset + value, value };
      offset += value;
    }
    catLayout[dim] = layout;
  });

  // --- 2. Compute link ribbons between adjacent dimensions ------------
  // For each pair of adjacent dimensions, we make flows:
  // link: {dimA, dimB, catA, catB, value, y0l, y1l, y0r, y1r}
  const links = [];

  for (let i = 0; i < dimensions.length - 1; i++) {
    const dimA = dimensions[i];
    const dimB = dimensions[i + 1];

    // Count combinations of categories between dimA and dimB
    const m = d3.rollup(
      data,
      v => v.length,
      d => d[dimA],
      d => d[dimB]
    );

    // For each dimension/category, we track running offsets for links
    const leftOffsets  = {};
    const rightOffsets = {};

    for (const catA of m.keys()) {
      leftOffsets[catA] = catLayout[dimA][catA].start;
    }
    for (const catB of catCounts[dimB].keys()) {
      rightOffsets[catB] = catLayout[dimB][catB].start;
    }

    for (const [catA, innerMap] of m.entries()) {
      for (const [catB, value] of innerMap.entries()) {
        const y0l = leftOffsets[catA];
        const y1l = y0l + value;
        leftOffsets[catA] = y1l;

        const y0r = rightOffsets[catB];
        const y1r = y0r + value;
        rightOffsets[catB] = y1r;

        links.push({
          dimA, dimB, catA, catB, value,
          y0l, y1l, y0r, y1r
        });
      }
    }
  }

  // Color by category of the first dimension, but you can change
  const firstDim = dimensions[0];
  const color = d3.scaleOrdinal()
    .domain(Array.from(catCounts[firstDim].keys()))
    .range(d3.schemeTableau10);

  // --- 3. Draw ribbons -------------------------------------------------
  function linkPath(l) {
    const x0 = x(l.dimA);
    const x1 = x(l.dimB);
    const y0a = yCountScale[l.dimA](l.y0l);
    const y1a = yCountScale[l.dimA](l.y1l);
    const y0b = yCountScale[l.dimB](l.y0r);
    const y1b = yCountScale[l.dimB](l.y1r);

    const xi = d3.interpolateNumber(x0, x1);
    const xMid = xi(0.5);

    return `
      M${x0},${y0a}
      C${xMid},${y0a} ${xMid},${y0b} ${x1},${y0b}
      L${x1},${y1b}
      C${xMid},${y1b} ${xMid},${y1a} ${x0},${y1a}
      Z
    `;
  }

  const ribbons = g.append("g")
    .attr("fill-opacity", 0.7)
    .attr("stroke", "none")
    .selectAll("path")
    .data(links)
    .join("path")
    .attr("d", linkPath)
    .attr("fill", d => color(d.catA))
    .append("title")
    .text(d => `${d.dimA}=${d.catA} → ${d.dimB}=${d.catB}\nCount: ${d.value}`);

  // --- 4. Draw category bars and axis labels --------------------------
  const barWidth = 18;

  dimensions.forEach(dim => {
    const xPos = x(dim);

    const groups = g.append("g").attr("transform", `translate(${xPos},0)`);

    const layout = catLayout[dim];
    const entries = Object.entries(layout);

    // Vertical bars for categories
    groups.selectAll("rect")
      .data(entries)
      .join("rect")
      .attr("x", -barWidth / 2)
      .attr("width", barWidth)
      .attr("y", d => yCountScale[dim](d[1].start))
      .attr("height", d => yCountScale[dim](d[1].end) - yCountScale[dim](d[1].start))
      .attr("fill", d =>
        dim === firstDim ? color(d[0]) : "#ccc"
      )
      .attr("stroke", "#333")
      .append("title")
      .text(d => `${dim} = ${d[0]}\nCount: ${d[1].value}`);

    // Category labels (to the left of each bar)
    groups.selectAll("text.cat-label")
      .data(entries)
      .join("text")
      .attr("class", "cat-label")
      .attr("x", -barWidth / 2 - 6)
      .attr("y", d => (yCountScale[dim](d[1].start) + yCountScale[dim](d[1].end)) / 2)
      .attr("dy", "0.35em")
      .attr("text-anchor", "end")
      .attr("font-size", 11)
      .text(d => d[0]);

    // Dimension titles at the top
    groups.append("text")
      .attr("x", 0)
      .attr("y", -10)
      .attr("text-anchor", "middle")
      .attr("font-weight", "bold")
      .text(dim);
  });
}
</script>

<style scoped>
svg {
  font-family: sans-serif;
}
</style>
