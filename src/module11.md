---
title: Module 11 — Sampling
toc: true
---

```js
import * as d3 from "npm:d3";
import {initializeWebGPU} from "./lib/webgpu.js";
import * as Inputs from "npm:@observablehq/inputs";
import {html} from "npm:htl";
```

# Module 11 · Sampling

This module builds the tools for making **fair** random choices, in
order: measures, probability, Monte Carlo estimators, and ways to generate
points with a chosen density. It then applies them to a worked example,
fair random lines, and runs them in WebGPU shaders. The WebGPU section
needs **Chrome or Edge 113+**. This handout teaches the *techniques*; it
is not a walkthrough of any graded assignment.

The code is part of the reading: each idea is built in small steps, most of
them checked by running them, and only plotting and setup code stays out of sight.

## Why Sampling?

Graphics keeps needing fair random choices in unusual spaces: points in a
pixel, possibly weighted by a filter; points on a lens or an area light;
directions on a hemisphere around a surface normal; and lines through a
region. The same machinery **estimates integrals** that have no closed
form, which is **Monte Carlo integration**, the basis of realistic
rendering.

Everything in this module starts from one primitive, the **canonical random
number** ${tex`\xi`} (the Greek letter *xi*), a value uniform on
${tex`[0, 1)`}. JavaScript already provides it, so we simply give it the
name the math uses:

```js echo
const xi = Math.random;   // canonical random number ξ in [0, 1)
```

Two D3 calls appear often. `d3.range(n)` builds the array
`[0, 1, ..., n - 1]`, so `d3.range(n).map(() => xi())` is "draw ${tex`n`}
samples". And `d3.mean(items, f)` averages `f(item)` over the items.

```js
const mean = (a) => d3.mean(a);
const variance = (a) => d3.variance(a);
function caption(label, node) {
  const wrap = document.createElement("div");
  wrap.innerHTML = `<div style="font:12px var(--sans-serif); opacity:.65; margin-bottom:4px">${label}</div>`;
  wrap.append(node);
  return wrap;
}
const row = (...nodes) => html`<div style="display:flex; gap:16px; flex-wrap:wrap; align-items:flex-start">${nodes}</div>`;
function squarePlot(points, {size = 220, domain = [-1, 1], r = 1.8, fill = "steelblue", extra = () => {}} = {}) {
  const x = d3.scaleLinear().domain(domain).range([6, size - 6]), y = d3.scaleLinear().domain(domain).range([size - 6, 6]);
  const svg = d3.create("svg").attr("viewBox", [0, 0, size, size]).attr("width", size).attr("height", size)
    .style("background", "var(--theme-background-alt, #f5f5f5)").style("border-radius", "8px");
  extra(svg, x, y);
  svg.append("g").selectAll("circle").data(points).join("circle")
    .attr("cx", (d) => x(d.x)).attr("cy", (d) => y(d.y)).attr("r", r).attr("fill", (d) => d.fill ?? fill);
  return svg.node();
}
```

## Integration and Measures

### Measures

A **measure** assigns a size to sets, matching our sense of length, area,
or volume. For area in the plane, the measure ${tex`A`} sends a subset of
the plane to a size in ${tex`[0, \infty]`}, with unit squares having
size 1. To be a measure, a function ${tex`\mu`} must satisfy

${tex.block`\mu(\varnothing) = 0, \qquad \mu(S \cup T) = \mu(S) + \mu(T) - \mu(S \cap T)`}

A single point, or a line in the plane, has zero area. Such sets are
**zero-measure** sets.

### Integrals are notation for measures

${tex.block`A(S) \equiv \int_{\mathbf x \in S} dA(\mathbf x)`}

Read it as "take every point in ${tex`S`} and add up its little piece of
area." To evaluate an integral, choose coordinates and expand ${tex`dA`},
for example ${tex`dA = dx\,dy`} or ${tex`dA = r\,dr\,d\phi`}. **Weighting**
by a nonnegative function creates a new measure:

${tex.block`\nu(S) = \int_{\mathbf x \in S} \lVert\mathbf x\rVert^2\, dA(\mathbf x)`}

Here ${tex`\nu`} counts area far from the origin more heavily than area near
it. Keep this idea in mind: a sampler that favors some regions is, in effect,
using a weighted measure like this one.

### Averages depend on the measure

The **average** of ${tex`f`} over ${tex`S`} with respect to ${tex`\mu`} is

${tex.block`\text{average}(f) = \frac{\int_S f\, d\mu}{\int_S d\mu}`}

The reading's example: ${tex`f(x,y) = x^2`} over ${tex`[0,2]^2`} with the
area measure has average ${tex`4/3`}. Choosing points **uniformly by
area** estimates it. To get such a point, choose each coordinate
independently and uniformly on ${tex`[0, 2]`}:

```js echo
function sampleByArea() {
  return {x: 2 * xi(), y: 2 * xi()};
}
```

Choosing points uniformly in some other coordinates quietly changes the
measure. To see this, cover the same square by picking a random radius and
angle from its center. A radius of up to ${tex`\sqrt 2`} reaches the
corners, and the loop tries again whenever a point lands outside the square:

```js echo
function sampleByPolar() {
  while (true) {
    const r = Math.SQRT2 * xi(), phi = 2 * Math.PI * xi();
    const p = {x: 1 + r * Math.cos(phi), y: 1 + r * Math.sin(phi)};
    if (p.x >= 0 && p.x <= 2 && p.y >= 0 && p.y <= 2) return p;
  }
}
```

Every radius is equally likely here, yet a ring near the center has far
less area than a ring near the edge. The same number of points shares a
smaller space, so points crowd toward the center. Both samplers feed the
same estimate, the sample average of ${tex`x^2`}:

```js echo
const averageXSquared = (points) => d3.mean(points, (p) => p.x * p.x);
```

```js
const avgN = view(Inputs.range([100, 20000], {value: 2000, step: 100, label: "points"}));
```

```js
(() => {
  const byArea = d3.range(avgN).map(sampleByArea);
  const byPolar = d3.range(avgN).map(sampleByPolar);
  return row(
    caption(`uniform in area: average x² ≈ ${averageXSquared(byArea).toFixed(4)}`, squarePlot(byArea.slice(0, 1500), {domain: [0, 2], r: 1.3})),
    caption(`uniform in (r, φ): average x² ≈ ${averageXSquared(byPolar).toFixed(4)}`, squarePlot(byPolar.slice(0, 1500), {domain: [0, 2], r: 1.3, fill: "orangered"})),
    html`<pre style="align-self:center">exact (area measure): ${(4 / 3).toFixed(4)}</pre>`
  );
})()
```

Raise the point count and the two estimates settle on **different** values:
about 1.33 for area and about 1.22 for polar. No amount of extra sampling
closes that gap. The second average is an honest average, but with respect
to a different measure. Since ${tex`dA = r\,dr\,d\phi`}, points uniform in
${tex`(r, \phi)`} have a density per unit area proportional to ${tex`1/r`}, so
this sampler computes an average weighted by ${tex`1/r`}, which favors the
center. Most sampling bugs are an unintended change of measure.

The hard part of many problems is choosing the **natural** measure. For
points in the plane it is area. For a set of **lines**, it is not obvious;
we return to lines in [Example: Fair Random Lines](#example-fair-random-lines),
once we can sample.

## Continuous Probability

### Probability density functions

A continuous random variable ${tex`x`} is described by its **probability
density function** (pdf) ${tex`p`}, and we write ${tex`x \sim p`}:

${tex.block`\text{Probability}(x \in [a, b]) = \int_a^b p(x)\, dx, \qquad p(x) \ge 0, \qquad \int_{-\infty}^{\infty} p(x)\, dx = 1`}

The value ${tex`p(x)`} is a **relative** likelihood, not a probability: it
can exceed 1. If ${tex`p(x_1) = 6`} and ${tex`p(x_2) = 3`}, values near
${tex`x_1`} are twice as likely as values near ${tex`x_2`}. The canonical
random number has ${tex`p(\xi) = 1`} on ${tex`[0, 1)`}.

### Expected value and variance

For ${tex`x \sim p`}, the **expected value** and **variance** are

${tex.block`E(f(x)) = \int f(x)\,p(x)\,dx, \qquad V(x) = E\big([x - E(x)]^2\big) = E(x^2) - [E(x)]^2`}

The first form of ${tex`V`} is easier to think about, and the second is
easier to compute. Scaling gives ${tex`V(cx) = c^2V(x)`}, and the
**standard deviation** ${tex`\sigma = \sqrt V`} is the typical size of the
deviation from the mean. Expectation is **linear even for correlated
variables**, a fact most of Monte Carlo rests on, while variances add only
for **uncorrelated** ones (independent variables, for example).

We can test both claims. The function below draws ${tex`N`} pairs with
${tex`x = \xi`}. The only difference between the two cases is where
${tex`y`} comes from: squaring the **same** ${tex`\xi`} ties ${tex`y`} to
${tex`x`}, while squaring a **fresh** ${tex`\xi'`} leaves them independent.

```js echo
function drawPairs(N, correlated) {
  const xs = d3.range(N).map(() => xi());
  const ys = xs.map((a) => (correlated ? a * a : xi() ** 2));
  return {xs, ys};
}
```

The output compares each sum of statistics with the statistic of the sum,
computed from `xs[i] + ys[i]`, using 200,000 pairs:

```js
const corrMode = view(Inputs.radio(["independent: y = ξ′²", "correlated: y = ξ²"], {value: "correlated: y = ξ²", label: "y"}));
```

```js
(() => {
  const {xs, ys} = drawPairs(200000, corrMode.startsWith("corr"));
  const sum = xs.map((v, i) => v + ys[i]);
  const f = (v) => v.toFixed(4);
  return html`<pre>E(x) = ${f(mean(xs))}   E(y) = ${f(mean(ys))}   E(x) + E(y) = ${f(mean(xs) + mean(ys))}   E(x + y) = ${f(mean(sum))}   (exact 1/2 + 1/3 = 0.8333)
V(x) = ${f(variance(xs))}   V(y) = ${f(variance(ys))}   V(x) + V(y) = ${f(variance(xs) + variance(ys))}   V(x + y) = ${f(variance(sum))}</pre>`;
})()
```

The expectations always add. With the correlated ${tex`y`}, the variance of
the sum is much **larger** than the sum of variances: about 0.339 instead
of 0.172. Large ${tex`x`} always comes with large ${tex`y`}, so the two
swing together and widen the spread of ${tex`x + y`}.

### Multidimensional random variables

On a space ${tex`S`} with measure ${tex`\mu`}, such as an area
(${tex`dA`}) or the directions on a unit sphere
(${tex`d\omega = \sin\theta\,d\theta\,d\phi`}, with ${tex`\theta`} the
polar angle from an axis and ${tex`\phi`} the azimuth around it):

${tex.block`\text{Probability}(\mathbf x \in S_i) = \int_{S_i} p(\mathbf x)\, d\mu, \qquad E\big(f(\mathbf x)\big) = \int_S f(\mathbf x)\, p(\mathbf x)\, d\mu`}

A point uniform on a disk of radius ${tex`R`} has
${tex`p = 1/(\pi R^2)`}. The chance that it lies in the inner half radius is

${tex.block`\int_0^{2\pi}\!\!\int_0^{R/2} \frac{1}{\pi R^2}\, r\, dr\, d\phi = 0.25`}

Here ${tex`\phi`} is uniform but ${tex`r`} is **not**. Uniform in area does
not mean uniform in each coordinate. The disk demo below measures this
0.25 directly.

### Estimated means and the law of large numbers

For independent, identically distributed (iid) samples,
${tex`\frac1N\sum x_i \to E(x)`}, and the variance of the
average is ${tex`V(x)/N`}. Let's watch this happen for ${tex`\xi^2`}, whose
exact mean is ${tex`1/3`}. One estimate is the average of ${tex`N`} samples:

```js echo
function estimateMeanOfXiSquared(N) {
  return d3.mean(d3.range(N), () => xi() ** 2);
}
```

The theory also predicts how far such an estimate should stray. Its
standard deviation is ${tex`\sigma/\sqrt N`}, where ${tex`\sigma`} comes
from the variance formula above:

```js echo
// V(ξ²) = E(ξ⁴) − E(ξ²)² = 1/5 − 1/9
const sigmaXiSquared = Math.sqrt(1 / 5 - 1 / 9);
```

The plot runs 40 independent estimates at the chosen ${tex`N`} and shades
the band ${tex`\pm 2\sigma/\sqrt N`} around the exact mean. The vertical
position of each dot has no meaning; it only keeps the dots from overlapping.

```js
const meanN = view(Inputs.range([2, 2000], {value: 20, step: 1, label: "N (samples per average)"}));
```

```js
(() => {
  const trials = d3.range(40).map((k) => ({k, est: estimateMeanOfXiSquared(meanN)}));
  const band = 2 * sigmaXiSquared / Math.sqrt(meanN);
  return Plot.plot({height: 120, x: {domain: [0, 1], label: "estimate of E(ξ²)"}, y: {axis: null, domain: [-1, 1]},
    marks: [
      Plot.rectX([0], {x1: 1 / 3 - band, x2: 1 / 3 + band, y1: -1, y2: 1, fill: "orange", fillOpacity: 0.15}),
      Plot.ruleX([1 / 3], {stroke: "crimson", strokeDasharray: "4,3"}),
      Plot.dot(trials, {x: "est", y: (d) => Math.sin(d.k * 7.3) * 0.7, fill: "steelblue", r: 3.5})
    ]});
})()
```

About 95% of the dots land in the band, and the band narrows only as
${tex`1/\sqrt N`}. Monte Carlo gives **statistical confidence**, not
certainty.

## Monte Carlo Integration

### The estimator and its error

The key step is to apply the definition of expected value to the ratio
${tex`g/p`}. The density in the definition cancels the one in the ratio:

${tex.block`E\left(\frac{g(\mathbf x)}{p(\mathbf x)}\right) = \int_S \frac{g(\mathbf x)}{p(\mathbf x)}\, p(\mathbf x)\, d\mu = \int_S g\, d\mu`}

So the integral we want is the expected value of ${tex`g/p`}, and a sample
average estimates an expected value:

${tex.block`\int_S g\, d\mu \approx \frac1N\sum_{i=1}^N \frac{g(\mathbf x_i)}{p(\mathbf x_i)}, \qquad \mathbf x_i \sim p`}

It works in any dimension, which is why it beats grid quadrature for
rendering. A grid with 10 points per axis needs ${tex`10^d`} samples in
${tex`d`} dimensions, while Monte Carlo's error ${tex`\sigma/\sqrt N`} has
no ${tex`d`} in it. The density ${tex`p`} must be **positive wherever
${tex`g`} is nonzero**.

The reading's running example is ${tex`\int_0^4 x\,dx = 8`}. A sampling
method needs two things: a way to **draw** ${tex`x \sim p`} and the **value**
${tex`p(x)`} used for the division. We describe four methods this way, each
drawing its samples by inverting a CDF (explained in
[Function inversion](#function-inversion-in-1d)). For example,
${tex`p = x/8`} has ${tex`P(x) = x^2/16`}, and solving ${tex`\xi = P(x)`}
gives ${tex`x = 4\sqrt\xi`}.

```js echo
const uniformMethod = {
  name: "uniform  p = 1/4", sample: () => 4 * xi(), pdf: () => 1 / 4
};
```

The other three are importance densities, which we return to shortly:

```js echo
const importanceMethods = [
  {name: "importance  p = (6 − x)/16",
   sample: () => 6 - Math.sqrt(36 - 32 * xi()), pdf: (x) => (6 - x) / 16},
  {name: "importance  p = (x + 2)/16",
   sample: () => -2 + Math.sqrt(4 + 32 * xi()), pdf: (x) => (x + 2) / 16},
  {name: "importance  p = x/8",
   sample: () => 4 * Math.sqrt(xi()), pdf: (x) => x / 8}
];
```

```js echo
const mcMethods = [uniformMethod, ...importanceMethods];
```

The estimator is the formula above turned into a loop. Here
${tex`g(x) = x`}, so each term is `x / method.pdf(x)`:

```js echo
function mcEstimate(method, N) {
  let sum = 0;
  for (let i = 0; i < N; i++) {
    const x = method.sample();
    sum += x / method.pdf(x);
  }
  return sum / N;
}
```

Try each method with 1,000 samples. All should land near 8. The last is
**exactly** 8, because ${tex`x / (x/8) = 8`} for every sample:

```js echo
mcMethods.map((method) => mcEstimate(method, 1000))
```

To compare the methods fairly, we need their typical error, not one lucky
run. The **root mean square (RMS) error** repeats an estimator and summarizes
how far it lands from the exact answer:

```js echo
function rmsError(estimate, exact, trials = 300) {
  const errors = d3.range(trials).map(() => estimate() - exact);
  return Math.sqrt(d3.mean(errors, (e) => e * e));
}
```

We add one more contender, previewing
[stratified sampling](#stratified-sampling). Instead of ${tex`N`}
independent samples, it takes one sample in each of ${tex`N`} equal slices
of ${tex`[0, 4]`}. Slice ${tex`i`} contains `x = 4 * (i + xi()) / N`, and
because each slice has width ${tex`4/N`}, the sum of the ${tex`x`} values is
scaled by that width:

```js echo
function stratifiedEstimate(N) {
  let sum = 0;
  for (let i = 0; i < N; i++) sum += 4 * (i + xi()) / N;
  return (4 / N) * sum;
}
```

The plot measures the RMS error of each method as ${tex`N`} grows, on
log–log axes, where a power law becomes a straight line:

```js
(() => {
  const Ns = [4, 8, 16, 32, 64, 128, 256, 512, 1024];
  const methods = [
    ...mcMethods.slice(0, 3).map((m) => ({name: m.name, estimate: (N) => mcEstimate(m, N)})),
    {name: "stratified  p = 1/4", estimate: stratifiedEstimate}
  ];
  const rows = methods.flatMap((m) => Ns.map((N) => ({method: m.name, N, rms: rmsError(() => m.estimate(N), 8)})));
  return Plot.plot({height: 280, width: 560, x: {type: "log", label: "N"}, y: {type: "log", label: "RMS error"}, color: {legend: true},
    marks: [Plot.line(rows, {x: "N", y: "rms", stroke: "method", marker: "dot"}), Plot.gridY({strokeOpacity: 0.1})]});
})()
```

The three plain Monte Carlo lines have slope ${tex`-\tfrac12`}: halving
the error costs four times the samples. Their **heights** differ with the
variance of ${tex`g/p`}. Stratification changes the **slope** to
${tex`-\tfrac32`} for this smooth integrand. The ${tex`p = x/8`} line is
missing because its error is exactly zero, which a log axis cannot show.

### Importance sampling

Importance sampling picks ${tex`p`} **shaped like** ${tex`g`} so that
${tex`g/p`} is nearly constant. If ${tex`p = g/I`} exactly (here
${tex`x/8`}; this needs ${tex`g \ge 0`}), the variance is **zero**, but
that requires knowing ${tex`I`}, the value being computed. A bad match is
worse than uniform: the
${tex`(6-x)/16`} density above puts most samples where ${tex`g`} is
small.

The effect is dramatic for a peaked integrand such as a bright light or a
glossy lobe. Take a narrow bump at ${tex`x = 0.5`}. Its integral over
${tex`[0, 1]`} is known, which lets us check the estimates:

```js echo
const peaked = (x) => Math.exp(-50 * (x - 0.5) ** 2);
// The factor is erf(√50 / 2) ≈ 0.9999994.
const peakedExact = Math.sqrt(Math.PI / 50) * 0.9999994267;
```

A rough match is enough to help. A **tent** density rises to a peak at the
same place. Its pdf integrates to 1, and inverting each half of its CDF
(${tex`2x^2`} on the left, ${tex`1 - 2(1-x)^2`} on the right) gives the
sampler:

```js echo
const tentPdf = (x) => (x < 0.5 ? 4 * x : 4 * (1 - x));
const sampleTent = () => {
  const u = xi();
  return u < 0.5 ? Math.sqrt(u / 2) : 1 - Math.sqrt((1 - u) / 2);
};
```

Both approaches now share one estimator. Uniform sampling is the special
case `sampleFrom = xi` with a pdf of 1:

```js echo
function estimatePeaked(sampleFrom, pdf, N) {
  return d3.mean(d3.range(N), () => {
    const x = sampleFrom();
    return peaked(x) / pdf(x);
  });
}
```

Each dot below is one complete estimate, 60 per method:

```js
const isN = view(Inputs.range([2, 200], {value: 16, step: 1, label: "N per estimate"}));
```

```js
(() => {
  const data = [
    ...d3.range(60).map((k) => ({k, method: "uniform", value: estimatePeaked(xi, () => 1, isN)})),
    ...d3.range(60).map((k) => ({k, method: "tent (importance)", value: estimatePeaked(sampleTent, tentPdf, isN)}))
  ];
  const rowOf = {"uniform": 1, "tent (importance)": 0};
  return Plot.plot({height: 170, marginLeft: 110, x: {label: "estimate", domain: [0, 2 * peakedExact]},
    y: {domain: [-0.5, 1.5], ticks: [0, 1], tickFormat: (v) => (v ? "uniform" : "tent (importance)"), label: null},
    marks: [Plot.ruleX([peakedExact], {stroke: "crimson", strokeDasharray: "4,3"}),
      Plot.dot(data, {x: "value", y: (d) => rowOf[d.method] + 0.3 * Math.sin(d.k * 7.3), fill: "seagreen", r: 3, fillOpacity: 0.6})]});
})()
```

At the same ${tex`N`}, the tent estimates cluster more tightly around the
true value (red line). The tent is only a rough match to the bump, yet it
cuts the variance of ${tex`g/p`} by about a factor of 3, worth three
times as many uniform samples.

### Stratified sampling

Split the domain into ${tex`N`} strata ${tex`S_i`} of **equal probability**
and take **one sample in each**, drawn from ${tex`p_i`} (${tex`p`}
restricted to ${tex`S_i`} and renormalized). Each term estimates
${tex`\int_{S_i} g`}, so the estimate is a plain sum, and the variances of
the independent terms add:

${tex.block`I \approx \sum_{i=1}^N \frac{g(\mathbf x_i)}{p_i(\mathbf x_i)}, \qquad V = \sum_{i=1}^N V\left(\frac{g(\mathbf x_i)}{p_i(\mathbf x_i)}\right)`}

`stratifiedEstimate` above is this formula for the running example. There,
${tex`p_i = N/4`} on each slice, so each term is ${tex`x_i \cdot 4/N`}, the
scaling you saw in the code.

The variance is **never higher** than without stratification, but there is no
general rate of improvement. The ${tex`21.3/N^3`} of the running example comes
from its smooth integrand; stratification helps most when ${tex`g`} is smooth
inside each stratum, and does not help at all for white noise.

**Jittering** a pixel (one random point in each cell of a grid) is
stratified sampling. In two dimensions, the strata are the cells of a
`side` × `side` grid. Index `k` picks a cell, and the random part chooses a
position inside it:

```js echo
function jitteredGrid(side) {
  return d3.range(side * side).map((k) => ({
    x: (k % side + xi()) / side,               // column + random offset
    y: (Math.floor(k / side) + xi()) / side    // row + random offset
  }));
}
```

We use this grid again for the point patterns and disk warps below.

### Monte Carlo results for the running example

Let's check the reading's variance table directly. Each row runs its
estimator 4,000 times at ${tex`N = 1000`} and takes the variance of the
results. For easy comparison, the measured variance is multiplied by
${tex`N`} (or ${tex`N^3`} for stratified), which should reproduce the
number in the theory column. The last column is the sample count needed for
a standard error of 0.008 (0.1% of 8), computed from the table's rounded
variances:

```js
(() => {
  const N = 1000, m = (name) => mcMethods.find((d) => d.name.includes(name));
  const rows = [
    {method: m("(6 − x)").name, theory: "56.8/N", scale: N, est: () => mcEstimate(m("(6 − x)"), N), needed: "≈ 887,500"},
    {method: m("1/4").name, theory: "21.3/N", scale: N, est: () => mcEstimate(m("1/4"), N), needed: "≈ 332,800"},
    {method: m("(x + 2)").name, theory: "6.3/N", scale: N, est: () => mcEstimate(m("(x + 2)"), N), needed: "≈ 98,400"},
    {method: m("x/8").name, theory: "0", scale: N, est: () => mcEstimate(m("x/8"), N), needed: "1"},
    {method: "stratified  p = 1/4", theory: "21.3/N³", scale: N ** 3, est: () => stratifiedEstimate(N), needed: "70"}
  ];
  return Inputs.table(rows.map(({method, theory, scale, est, needed}) => ({
    method, theory, "measured (same units)": +(variance(d3.range(4000).map(est)) * scale).toFixed(1), "N for error 0.008": needed
  })), {sort: null});
})()
```

The measured values match the table. Stratified sampling is often far
better than importance sampling, and the two can be combined.

### Quasi–Monte Carlo

Replace random points with **quasi-random** points: deterministic, but
evenly spread, so that the number of points in any region ${tex`R`} of the
unit square is about ${tex`|R|\,N`}. The **radical inverse**
${tex`\Phi_b(k)`} mirrors the base-${tex`b`} digits of ${tex`k`} about the
radix point, for example ${tex`6 = 110_2 \mapsto 0.011_2 = 0.375`}.

The code reads the digits of `k` from the lowest up. The lowest digit
becomes the first digit after the point, which is worth ${tex`1/b`}, and each
later digit is worth ${tex`b`} times less:

```js echo
function radicalInverse(k, base) {
  let result = 0;
  for (let placeValue = 1 / base; k > 0; placeValue /= base) {
    result += placeValue * (k % base);   // k % base is the lowest digit
    k = Math.floor(k / base);            // drop that digit
  }
  return result;
}
```

Trace `radicalInverse(6, 2)`. The digits of 6, lowest first, are 0, 1, 1,
worth 0.5, 0.25, and 0.125, so the result is
${tex`0 + 0.25 + 0.125`}:

```js echo
radicalInverse(6, 2)
```

Because the lowest digit changes on every step, consecutive values jump
across the interval rather than crawl along it: base 2 starts 0.5, 0.25,
0.75, 0.125, each new point falling into a gap left by the earlier ones.

The **Halton sequence** makes point ${tex`k`} equal to
${tex`(\Phi_2(k), \Phi_3(k), \dots)`}, with one prime base per dimension.
The **Hammersley set** is ${tex`(k/N, \Phi_2(k))`} for ${tex`k = 0, \dots, N - 1`}, which needs ${tex`N`}
in advance. Halton usually starts at ${tex`k = 1`}, since point 0 is the corner ${tex`(0, 0)`}; the plots
below do both.

```js echo
const halton = (k) => ({x: radicalInverse(k, 2), y: radicalInverse(k, 3)});
const hammersley = (k, N) => ({x: k / N, y: radicalInverse(k, 2)});
```

How do we measure "evenly spread"? For a box ${tex`[0, a) \times [0, b)`},
the fraction of points inside should equal the box's area
${tex`ab`}. This function tries 400 scattered boxes and reports the worst
mismatch:

```js echo
function worstBoxError(points) {
  return d3.max(d3.range(400), (k) => {
    const a = (k * 0.6180339887) % 1, b = (k * 0.7548776662) % 1;
    const inBox = points.filter((p) => p.x < a && p.y < b).length;
    return Math.abs(inBox / points.length - a * b);
  });
}
```

```js
const patternN = view(Inputs.range([16, 256], {value: 64, step: 1, label: "N (rounded to a square for grids)"}));
```

```js
(() => {
  const side = Math.max(2, Math.round(Math.sqrt(patternN))), n = side * side;
  const sets = [
    ["random", d3.range(n).map(() => ({x: xi(), y: xi()}))],
    ["jittered", jitteredGrid(side)],
    ["regular", d3.range(n).map((k) => ({x: (k % side + 0.5) / side, y: (Math.floor(k / side) + 0.5) / side}))],
    ["Halton (2, 3)", d3.range(1, n + 1).map(halton)],
    ["Hammersley", d3.range(n).map((k) => hammersley(k, n))]
  ];
  return row(...sets.map(([label, pts]) => caption(`${label}: worst box error ${worstBoxError(pts).toFixed(3)}`, squarePlot(pts, {size: 160, domain: [0, 1], r: 2}))));
})()
```

Random points typically do worst. The others spread evenly, but the regular grid's
structure can **alias** (Module 06). Quasi-random points can replace random
ones **anywhere** a random point in ${tex`[0,1]^d`} is used.

## Choosing Random Points

### The problem: warping samples

The estimator needs samples ${tex`\mathbf x_i \sim p`} **and** the value
${tex`p(\mathbf x_i)`}. We can generate well-spread canonical pairs
${tex`(\xi_1, \xi_2)`} on the unit square, and we must **warp** them to
other domains and densities. For a disk, the naive mapping covers the disk
unevenly, as the demo below shows. We need a mapping that sends equal
areas to equal areas.

### Function inversion in 1D

To sample a density ${tex`p`}, compute its **cumulative distribution
function** ${tex`P`} and invert it, ${tex`x = P^{-1}(\xi)`}. This works
because

${tex.block`\text{Probability}\big(P^{-1}(\xi) < x\big) = \text{Probability}\big(\xi < P(x)\big) = P(x)`}

For ${tex`p(x) = \tfrac32x^2`} on ${tex`[-1,1]`},
${tex`P(x) = (x^3 + 1)/2`}, so ${tex`x = \sqrt[3]{2\xi - 1}`}. The entire
sampler is one line:

```js echo
const warpCubic = (u) => Math.cbrt(2 * u - 1);
```

Feed it evenly spaced values of ${tex`\xi`} to see what it does:

```js echo
[0, 0.25, 0.5, 0.75, 1].map(warpCubic)
```

The middle half of the ${tex`\xi`} values reaches ±0.79, so the other half
lands in the small stretches beyond it. That is the density we asked for:
${tex`p`} is largest near ±1 and zero at the center.

In the demo, the left plot connects stratified ${tex`\xi`} values,
`(i + xi()) / n`, to their warped positions. The right plot compares a
histogram of 40,000 warped samples with ${tex`p`}.

```js
const invN = view(Inputs.range([10, 40], {value: 16, step: 1, label: "jittered ξ values"}));
```

```js
(() => {
  const xis = d3.range(invN).map((i) => (i + xi()) / invN);       // stratified ξ
  const links = xis.map((u) => ({x1: 2 * u - 1, x2: warpCubic(u)}));
  const many = d3.range(40000).map(() => warpCubic(xi()));
  return row(
    Plot.plot({width: 320, height: 200, x: {domain: [-1, 1], label: "top: 2ξ − 1   bottom: x = P⁻¹(ξ)"}, y: {axis: null, domain: [-0.1, 1.1]},
      marks: [Plot.ruleY([0, 1], {stroke: "#ccc"}), Plot.link(links, {x1: "x1", y1: 1, x2: "x2", y2: 0, stroke: "steelblue", strokeOpacity: 0.6}),
        Plot.dot(links, {x: "x1", y: 1, fill: "orange", r: 3}), Plot.dot(links, {x: "x2", y: 0, fill: "steelblue", r: 3})]}),
    Plot.plot({width: 320, height: 200, x: {label: "x"}, y: {label: "density"},
      marks: [Plot.rectY(many, Plot.binX({y: (bin) => bin.length / many.length / 0.05}, {x: (d) => d, interval: 0.05, fill: "steelblue", fillOpacity: 0.5})),
        Plot.line(d3.range(-1, 1.001, 0.02), {x: (d) => d, y: (d) => 1.5 * d * d, stroke: "crimson", strokeWidth: 2})]})
  );
})()
```

The warp pulls the samples toward the ends, where ${tex`p`} is large, and
the histogram matches ${tex`p`} (red). Because ${tex`P^{-1}`} is
monotonic, each stratum of ${tex`\xi`} maps to one stratum of ${tex`x`}:
**stratification survives the warp**.

### Inversion in 2D: the disk

For a 2D density ${tex`p(x, y)`}, pick ${tex`x`} from the **marginal**
density ${tex`\int p(x, y)\,dy`}, then pick ${tex`y`} from the
**conditional** density along that slice,
${tex`p(x_i, y) / \int p(x_i, y')\,dy'`}. If ${tex`p`} is **separable**,
${tex`p(x, y) = g(x)\,h(y)`}, invert each dimension on its own.

In other words, this is 1D inversion done twice. The marginal density describes
${tex`x`} alone, with ${tex`y`} added up. Once ${tex`x_i`} is chosen, the
conditional density describes ${tex`y`} along the line ${tex`x = x_i`}, and the
division rescales it to total 1.

**Book erratum:** the book picks ${tex`y`} from
${tex`F(x_i, y) / F(x_i, y_{\max})`}, where ${tex`F`} is the joint CDF. That
ratio describes ${tex`y`} given ${tex`x < x_i`}, not ${tex`x = x_i`}, so it is
right only for separable densities such as the disk.

A uniform disk is separable in ${tex`(r, \phi)`}, with
${tex`dA = r\,dr\,d\phi`}:

${tex.block`F(r_0, \phi_0) = \int_0^{\phi_0}\!\!\int_0^{r_0} \frac{r\, dr\, d\phi}{\pi R^2} = \frac{\phi_0}{2\pi}\cdot\frac{r_0^2}{R^2} \quad\Longrightarrow\quad \phi = 2\pi\xi_1, \quad r = R\sqrt{\xi_2}`}

To compare this with the naive ${tex`r = R\xi_2`}, separate the part they
share from the part that differs. Both turn a canonical pair into polar
coordinates, here with ${tex`R = 1`}. The pair is a point `{x, y}`, the
format `jitteredGrid` produces, and they differ only in the radius function:

```js echo
function warpToDisk(canonical, radiusOf) {
  const phi = 2 * Math.PI * canonical.x, r = radiusOf(canonical.y);
  return {x: r * Math.cos(phi), y: r * Math.sin(phi)};
}
const naiveRadius = (xi2) => xi2;
const areaRadius = (xi2) => Math.sqrt(xi2);
```

The square root fixes the crowding. Radius 0.5 is where ${tex`\sqrt{\xi_2}`}
gives 0.5, at ${tex`\xi_2 = 0.25`}, so a quarter of the samples land in the
inner half radius, matching the earlier probability of ${tex`0.25`}. The
naive radius sends half of them there. We can measure that fraction:

```js echo
const innerFraction = (points) =>
  points.filter((p) => Math.hypot(p.x, p.y) < 0.5).length / points.length;
```

The orange circle marks the inner half radius. Both plots use the same 576
canonical pairs, either jittered or fully random:

```js
const diskJitter = view(Inputs.toggle({label: "jitter (ξ₁, ξ₂) on a 24 × 24 grid", value: true}));
```

```js
(() => {
  const canonical = diskJitter ? jitteredGrid(24) : d3.range(24 * 24).map(() => ({x: xi(), y: xi()}));
  const naive = canonical.map((p) => warpToDisk(p, naiveRadius)), area = canonical.map((p) => warpToDisk(p, areaRadius));
  const ring = (svg, x, y) => svg.append("circle").attr("cx", x(0)).attr("cy", y(0)).attr("r", x(0.5) - x(0)).attr("fill", "none").attr("stroke", "orange").attr("stroke-dasharray", "3,2");
  return row(
    caption(`naive r = ξ₂: inner fraction ${innerFraction(naive).toFixed(3)}`, squarePlot(naive, {extra: ring})),
    caption(`r = √ξ₂: inner fraction ${innerFraction(area).toFixed(3)}`, squarePlot(area, {extra: ring}))
  );
})()
```

With jitter on, the fractions are exactly 0.500 and 0.250, because whole rows
of strata map inside the circle: stratification survives this warp too. With
jitter off, they fluctuate around those values. The naive disk also shows
visible crowding at the center, while the square-root warp covers the disk evenly.

### Sampling the hemisphere

For diffuse and glossy reflection, sample a direction ${tex`\omega`} around
an axis ${tex`\mathbf w`} with density per solid angle
${tex`p(\omega) = \frac{n+1}{2\pi}\cos^n\theta`}, where ${tex`\theta`} is
the angle from ${tex`\mathbf w`}, ${tex`\phi`} the azimuth, and ${tex`n`} a
Phong-like exponent. Multiplying by ${tex`\sin\theta`} and integrating out
${tex`\phi`} gives the ${tex`\theta`}-CDF ${tex`1 - \cos^{n+1}\theta`}, so

${tex.block`\phi = 2\pi\xi_1, \qquad \theta = \arccos\left((1 - \xi_2)^{\frac{1}{n+1}}\right)`}

The direction is
${tex`\mathbf a = (\cos\phi\sin\theta,\ \sin\phi\sin\theta,\ \cos\theta)`} in
an orthonormal basis whose ${tex`\mathbf w`} is the lobe's axis, either the
normal or the mirror direction. For a lobe around the mirror direction,
discard directions below the surface.

In code, there is no need to call `acos`. The inversion gives
${tex`\cos\theta`} directly, and ${tex`\sin\theta`} follows from
${tex`\sin^2\theta + \cos^2\theta = 1`}. The result is in local coordinates,
with the axis ${tex`\mathbf w`} along ${tex`z`}:

```js echo
function sampleCosPowerHemisphere(n, u1 = xi(), u2 = xi()) {
  const phi = 2 * Math.PI * u1;
  const cosTheta = (1 - u2) ** (1 / (n + 1));
  const sinTheta = Math.sqrt(1 - cosTheta * cosTheta);
  return {
    x: Math.cos(phi) * sinTheta, y: Math.sin(phi) * sinTheta, z: cosTheta
  };
}
```

The left plot looks down on the hemisphere (each direction's ${tex`x, y`});
the right compares the histogram of ${tex`\theta`} with its exact density
${tex`(n+1)\cos^n\theta\sin\theta`}:

```js
const cosN = view(Inputs.range([0, 64], {value: 1, step: 1, label: "exponent n (0 = uniform, 1 = cosine)"}));
```

```js
(() => {
  const dirs = d3.range(30000).map(() => sampleCosPowerHemisphere(cosN));
  const thetas = dirs.map((d) => Math.acos(d.z)), bw = Math.PI / 2 / 40;
  const ring = (svg, x, y) => svg.append("circle").attr("cx", x(0)).attr("cy", y(0)).attr("r", x(1) - x(0)).attr("fill", "none").attr("stroke", "#bbb");
  return row(
    caption("top view of 1500 directions", squarePlot(dirs.slice(0, 1500), {r: 1.4, extra: ring})),
    Plot.plot({width: 340, height: 220, x: {label: "θ (radians)", domain: [0, Math.PI / 2]}, y: {label: "density"},
      marks: [Plot.rectY(thetas, Plot.binX({y: (b) => b.length / thetas.length / bw}, {x: (d) => d, interval: bw, fill: "steelblue", fillOpacity: 0.5})),
        Plot.line(d3.range(0, Math.PI / 2, 0.01), {x: (t) => t, y: (t) => (cosN + 1) * Math.cos(t) ** cosN * Math.sin(t), stroke: "crimson", strokeWidth: 2})]})
  );
})()
```

At ${tex`n = 0`} directions are uniform over the hemisphere, so the top
view crowds near the rim. At ${tex`n = 1`} the top view is a uniform disk:
cosine-weighted sampling is just disk sampling lifted to the hemisphere,
${tex`\mathbf a = (\cos 2\pi\xi_1\sqrt{\xi_2},\ \sin 2\pi\xi_1\sqrt{\xi_2},\ \sqrt{1 - \xi_2})`}.
Large ${tex`n`} concentrates samples in a narrow glossy lobe.

### Rejection sampling

Pick points in an easy region and **keep** those that land in the target.
For a disk, keep ${tex`(x,y)`} in ${tex`[-1,1]^2`} with
${tex`x^2 + y^2 < 1`}. The same idea samples any ${tex`p`} on
${tex`[a, b]`} with ${tex`p < M`}: pick points in
${tex`[a,b] \times [0,M]`} and keep those under the curve. Normalizing
points kept in the unit **ball** (52% accepted), dividing each by its length, gives uniform **directions**;
skip points very near the center, where that division blows up.

The code for the disk is a uniform draw followed by a filter,
`drawCandidates(n).filter(inUnitDisk)`:

```js echo
const inUnitDisk = (p) => p.x * p.x + p.y * p.y < 1;
const drawCandidates = (n) =>
  d3.range(n).map(() => ({x: 2 * xi() - 1, y: 2 * xi() - 1}));
```

We pay for this simplicity with wasted samples. The expected fraction kept is
the target's area divided by the box's area, ${tex`\pi/4 \approx 0.785`}. In
the plot, blue candidates are kept and red ones are rejected:

```js
const rejectN = view(Inputs.range([100, 3000], {value: 800, step: 100, label: "candidates"}));
```

```js
(() => {
  const cands = drawCandidates(rejectN);
  cands.forEach((p) => (p.fill = inUnitDisk(p) ? "steelblue" : "#d55"));
  const kept = cands.filter(inUnitDisk).length;
  return row(squarePlot(cands, {r: 2}), html`<pre style="align-self:center">kept ${kept} of ${rejectN} = ${(kept / rejectN).toFixed(3)}   (π/4 = ${(Math.PI / 4).toFixed(3)})</pre>`);
})()
```

The price rises sharply with dimension. In ${tex`d`} dimensions, the
acceptance rate is the volume of the ball divided by the volume of the cube,
${tex`2^d`}. Ball volumes follow the recurrence
${tex`V_d = (2\pi/d)\,V_{d-2}`}:

```js echo
const ballVolume = (d) =>
  d === 0 ? 1 : d === 1 ? 2 : (2 * Math.PI / d) * ballVolume(d - 2);
const acceptanceRate = (d) => ballVolume(d) / 2 ** d;
```

For ${tex`d = 2, 3, 6, 10`}, the rate collapses. At ${tex`d = 10`}, only about
one candidate in 400 survives:

```js echo
[2, 3, 6, 10].map(acceptanceRate)
```

Rejection is simple and works for any shape, but it wastes samples,
collapses in high dimensions, and is **hard to stratify**: a jittered
grid of candidates leaves an irregular set after rejection. Use it for
debugging or when nothing else works.

### Metropolis sampling

To sample in proportion to ${tex`f`} when you can only **evaluate** it (it
need not be normalized), start at any ${tex`\mathbf x`} with
${tex`f(\mathbf x) > 0`} and repeat:

1. Propose a move ${tex`\mathbf y \sim t(\mathbf x \to \mathbf y)`}.
2. Accept it with probability
   ${tex`a(\mathbf x \to \mathbf y) = \min\left(1,\ \frac{f(\mathbf y)\, t(\mathbf y \to \mathbf x)}{f(\mathbf x)\, t(\mathbf x \to \mathbf y)}\right)`}.
   Otherwise, keep ${tex`\mathbf x`}.

This balances the "flow" between every pair of points:
${tex`f(\mathbf x)\,t(\mathbf x \to \mathbf y)\,a(\mathbf x \to \mathbf y) = f(\mathbf y)\,t(\mathbf y \to \mathbf x)\,a(\mathbf y \to \mathbf x)`}.
For a **symmetric** proposal, such as the small Gaussian step below, the
${tex`t`} terms cancel and ${tex`a = \min(1, f(\mathbf y)/f(\mathbf x))`}.

Our target has two bumps of different heights. It is not normalized, and the
sampler never needs its total area:

```js echo
const bump = (x, center, width) => Math.exp(-(((x - center) / width) ** 2));
const metroF = (x) =>
  x < 0 || x > 1 ? 0 : 0.6 * bump(x, 0.25, 0.06) + bump(x, 0.7, 0.1);
```

Evaluate it at the two peaks and the valley between them. We expect about 0.6,
a value near 0, and 1:

```js echo
[0.25, 0.5, 0.7].map(metroF)
```

The proposal is a small Gaussian step. `gaussian()` turns two canonical
numbers into a standard normal value using the **Box–Muller transform**. The
resulting step is symmetric: moving from ${tex`x`} to ${tex`y`} is as likely as
the reverse.

```js echo
function gaussian() {
  return Math.sqrt(-2 * Math.log(1 - xi())) * Math.cos(2 * Math.PI * xi());
}
```

One step follows the two numbered rules. A move to a higher value of
${tex`f`} makes the ratio at least 1, so it is always accepted. A move
downhill is accepted only sometimes, which lets the chain cross valleys
without settling at a peak:

```js echo
function metropolisStep(f, x, stepSize) {
  const y = x + stepSize * gaussian();              // 1. propose
  const accept = xi() < Math.min(1, f(y) / f(x));   // 2. accept or reject
  return accept ? y : x;
}
```

The chain is that step repeated, starting from `x = 0.5`, where
${tex`f > 0`}. One detail is easy to miss: a rejected move still records
`x` again. Dropping those repeats would make the samples follow the wrong
density.

```js echo
function metropolis(f, steps, stepSize, x = 0.5) {
  const chain = [];
  for (let i = 0; i < steps; i++) {
    x = metropolisStep(f, x, stepSize);
    chain.push(x);
  }
  return chain;
}
```

Run a short chain to see this. Repeated values in the output are rejected moves:

```js echo
metropolis(metroF, 14, 0.1)
```

The chain starts wherever we put it, so the first samples still reflect that
choice. We therefore discard them before using the rest, here with
`chain.slice(500)`. The left plot is a histogram of the remaining samples.
The right plot shows the path of the first 600 steps. The acceptance rate
counts how often consecutive samples differ.

```js
const metroArea = d3.sum(d3.range(0, 1, 1e-4), (x) => metroF(x + 5e-5) * 1e-4);   // only to scale the red curve
const metroForm = view(Inputs.form({
  steps: Inputs.range([1000, 100000], {value: 20000, step: 1000, label: "steps"}),
  step: Inputs.range([0.005, 1], {value: 0.1, step: 0.005, label: "proposal step size"})
}));
```

```js
(() => {
  const chain = metropolis(metroF, metroForm.steps, metroForm.step);
  const rate = d3.mean(d3.range(1, chain.length), (i) => (chain[i] !== chain[i - 1] ? 1 : 0));
  const kept = chain.slice(500), bw = 0.02;                // discard the start-up samples
  return html`<div>${row(
    Plot.plot({width: 340, height: 200, x: {label: "x", domain: [0, 1]}, y: {label: "density"},
      marks: [Plot.rectY(kept, Plot.binX({y: (b) => b.length / kept.length / bw}, {x: (d) => d, interval: bw, fill: "steelblue", fillOpacity: 0.5})),
        Plot.line(d3.range(0, 1, 0.005), {x: (d) => d, y: (d) => metroF(d) / metroArea, stroke: "crimson", strokeWidth: 2})]}),
    Plot.plot({width: 340, height: 200, x: {label: "step"}, y: {label: "x", domain: [0, 1]},
      marks: [Plot.line(chain.slice(0, 600).map((x, i) => ({i, x})), {x: "i", y: "x", stroke: "seagreen"})]})
  )}<pre>acceptance rate ${(rate * 100).toFixed(1)}%</pre></div>`;
})()
```

The histogram matches ${tex`f/\int f`} (red). The trace shows that samples
are **correlated**. With tiny steps the chain rarely jumps between the two
bumps. With huge steps most proposals are rejected. In practice the first samples are thrown away
(**burn-in**) while the chain forgets its arbitrary start. And because the samples follow
${tex`f/\int f`}, using them as ${tex`p`} in ${tex`g/p`} also needs the total ${tex`\int f`}, estimated separately. Metropolis Light
Transport uses the same idea on light paths.

## Example: Fair Random Lines

### A fair measure for lines

What does "a random line through the square" mean? A line is a **point in
a dual space**: slope and ${tex`y`}-intercept ${tex`(m, b)`}, or the angle
${tex`\phi \in (-\pi/2, \pi/2)`} it makes with the ${tex`x`}-axis and the
intercept, ${tex`(\phi, b)`}. But ${tex`dm\,db`} is unfair, and so is
${tex`d\phi\,db`}: a bundle of width ${tex`w`} at angle ${tex`\phi`} spans
${tex`w/\cos\phi`} of intercept, so steep bundles get too much weight. A
**fair** measure gives equal-width bundles of lines the same measure,
whatever their position or angle.

| Line parameters | Fair measure |
|---|---|
| angle–intercept ${tex`(\phi, b)`} | ${tex`\cos\phi\, d\phi\, db`} |
| slope–intercept ${tex`(m, b)`} | ${tex`dm\, db \,/\, (1 + m^2)^{3/2}`} (substitute ${tex`m = \tan\phi`}) |

### Normal coordinates for lines

In this section, ${tex`r`} and ${tex`\theta`} describe **lines**, not disks
or directions. Describe a line by its distance ${tex`r`} from the origin
and the angle ${tex`\theta`} of its normal:

${tex.block`x\cos\theta + y\sin\theta - r = 0, \qquad d\mu = dr\, d\theta`}

The measure of a set of lines is simply an **area** in ${tex`(r, \theta)`}
space, so fair lines are **uniform points** in that space.

### Lines in 3D

Lines in 3D are **4D** objects. A line crossing the ${tex`xy`} plane at
${tex`(x, y)`}, with direction at polar angle ${tex`\theta_d`} from the
${tex`z`}-axis and azimuth ${tex`\phi_d`}, has

${tex.block`d\mu = \lvert\cos\theta_d\rvert\; dx\,dy\; \sin\theta_d\,d\theta_d\,d\phi_d`}

The factor ${tex`\lvert\cos\theta_d\rvert\,dx\,dy`} is the bundle's
**cross-section**, the 3D version of the ${tex`\cos\phi`} in 2D. (The book
omits this factor.) Two uniform random points on a sphere give uniformly
distributed lines through it. A uniform point on a sphere needs only a
uniform ${tex`z`} and a uniform azimuth:

```js echo
function randomOnSphere() {
  const z = 2 * xi() - 1, s = Math.sqrt(1 - z * z), phi = 2 * Math.PI * xi();
  return [s * Math.cos(phi), s * Math.sin(phi), z];
}
```

Here is a check: a fair line through a unit sphere crosses a perpendicular
disk uniformly by area, so it passes within half the radius of the center
with probability 0.25. The midpoint of the chord is the line's closest point
to the center, so we only need the midpoint's distance from the origin:

```js echo
function lineWithinHalfRadius() {
  const a = randomOnSphere(), b = randomOnSphere();
  return Math.hypot(a[0] + b[0], a[1] + b[1], a[2] + b[2]) / 2 < 0.5;
}
```

The fraction of 200,000 lines that pass this test should be close to 0.25:

```js echo
d3.mean(d3.range(200000), () => (lineWithinHalfRadius() ? 1 : 0))
```

### Random lines through a square

For the unit square ${tex`[0,1]^2`} (origin at a corner,
${tex`r \ge 0`}, ${tex`\theta \in [-\pi, \pi)`}),
${tex`r_{\max}(\theta)`} is the distance of the farthest line at angle
${tex`\theta`} that still touches the square. Sample **uniformly under**
it: choose ${tex`\theta = P^{-1}(\xi_1)`} for
${tex`p(\theta) = r_{\max}(\theta)/4`}, then set
${tex`r = \xi_2\, r_{\max}(\theta)`}. The 4 is
${tex`\int r_{\max}\,d\theta`}, the square's **perimeter**. The formulas
below are piecewise because the farthest corner of the square changes with
${tex`\theta`}: it is ${tex`(1, 0)`}, then ${tex`(1, 1)`}, then ${tex`(0, 1)`},
and no line with ${tex`r \ge 0`} touches the square in the first range.
Inverting the CDF piece by piece:

${tex.block`r_{\max}(\theta) = \begin{cases}
0 & \theta \in [-\pi, -\tfrac\pi2] \\
\cos\theta & \theta \in [-\tfrac\pi2, 0] \\
\sqrt2\cos(\theta - \tfrac\pi4) & \theta \in [0, \tfrac\pi2] \\
\sin\theta & \theta \in [\tfrac\pi2, \pi]
\end{cases}
\qquad
P(\theta) = \begin{cases}
0 \\
(1 + \sin\theta)/4 \\
\big(1 + \tfrac{\sqrt2}{2}\sin(\theta - \tfrac\pi4)\big)/2 \\
(3 - \cos\theta)/4
\end{cases}`}

${tex.block`\theta = \begin{cases}
\arcsin(4\xi_1 - 1) & \xi_1 < \tfrac14 \\
\arcsin\big(\sqrt2\,(2\xi_1 - 1)\big) + \tfrac\pi4 & \xi_1 \in [\tfrac14, \tfrac34] \\
\arccos(3 - 4\xi_1) & \xi_1 > \tfrac34
\end{cases}`}

**Book erratum:** the book prints ${tex`\tfrac{\sqrt2}{2}`} in the middle
branch; solving the middle ${tex`P`} gives ${tex`\sqrt2`}.

Each case of those formulas becomes one branch of a function. First
${tex`r_{\max}`}:

```js echo
function rMax(theta) {
  if (theta < -Math.PI / 2) return 0;
  if (theta < 0) return Math.cos(theta);
  if (theta < Math.PI / 2) return Math.SQRT2 * Math.cos(theta - Math.PI / 4);
  return Math.sin(theta);
}
```

Then the inverse CDF:

```js echo
function sampleTheta(u) {
  if (u < 1 / 4) return Math.asin(4 * u - 1);
  if (u <= 3 / 4) return Math.asin(Math.SQRT2 * (2 * u - 1)) + Math.PI / 4;
  return Math.acos(3 - 4 * u);
}
```

A piecewise inverse is easy to get wrong, so test the seams. The branches
must join up, and ${tex`\xi_1 = 0, \tfrac14, \tfrac34, 1`} should give
${tex`\theta = -\tfrac\pi2, 0, \tfrac\pi2, \pi`}, or about -1.571, 0, 1.571,
and 3.142. The second value prints as a tiny number near ${tex`10^{-16}`}. That
is floating-point rounding error, effectively 0. This is also the check that
exposes the book's erratum:

```js echo
[0, 1 / 4, 3 / 4, 1].map(sampleTheta)
```

A fair line now takes two steps: choose an angle in proportion to the
available ${tex`r_{\max}`}, then choose a distance uniformly below that limit.

```js echo
function fairLine() {
  const theta = sampleTheta(xi());
  return {theta, r: xi() * rMax(theta)};
}
```

For comparison, here is the obvious alternative: the line through two
uniform random points. The normal is perpendicular to `b - a`. If that normal
gives a negative `r`, the second return describes the same line with the
normal flipped, which keeps ${tex`r \ge 0`}.

```js echo
function naiveLine() {
  const a = {x: xi(), y: xi()}, b = {x: xi(), y: xi()};
  const theta = Math.atan2(b.x - a.x, -(b.y - a.y));
  const r = a.x * Math.cos(theta) + a.y * Math.sin(theta);
  if (r >= 0) return {theta, r};
  return {theta: theta < 0 ? theta + Math.PI : theta - Math.PI, r: -r};
}
```

A test of fairness: the chance that a line hits a small disk should depend
only on the disk's size, **not on where the disk is**. In fact, the measure
of the lines hitting a convex shape is its perimeter, so a fair line hits a
disk of radius 0.06 with probability ${tex`2\pi(0.06)/4 \approx 9.42\%`}.

Normal coordinates make the test short. The expression
${tex`x\cos\theta + y\sin\theta - r`} is the signed distance from a point
to the line, so a line hits a disk when that distance at the disk's center
is smaller than the radius:

```js echo
const hits = ({theta, r}, c, radius) =>
  Math.abs(c.x * Math.cos(theta) + c.y * Math.sin(theta) - r) < radius;
const hitRate = (makeLine, c, radius, trials = 40000) =>
  d3.mean(d3.range(trials), () => (hits(makeLine(), c, radius) ? 1 : 0));
```

The plots show ${tex`(r, \theta)`} space with ${tex`r_{\max}`} in red, then
40 of the lines through the square with the two test disks:

```js
const lineMethod = view(Inputs.radio(["fair: uniform in (r, θ)", "naive: through two random points"], {value: "fair: uniform in (r, θ)", label: "lines"}));
```

```js
(() => {
  const make = lineMethod.startsWith("fair") ? fairLine : naiveLine;
  const disks = [{x: 0.5, y: 0.5, label: "center"}, {x: 0.875, y: 0.875, label: "corner"}], radius = 0.06, trials = 40000;
  const rates = disks.map((c) => hitRate(make, c, radius, trials));
  const lines = d3.range(40).map(make);
  const dual = Plot.plot({width: 300, height: 260, x: {label: "θ", domain: [-Math.PI, Math.PI]}, y: {label: "r", domain: [0, 1.5]},
    marks: [Plot.dot(d3.range(1500).map(make), {x: "theta", y: "r", r: 1, fill: "steelblue"}),
      Plot.line(d3.range(-Math.PI, Math.PI, 0.01), {x: (t) => t, y: rMax, stroke: "crimson", strokeWidth: 2})]});
  const size = 260, x = d3.scaleLinear([0, 1], [10, size - 10]), y = d3.scaleLinear([0, 1], [size - 10, 10]);
  const svg = d3.create("svg").attr("viewBox", [0, 0, size, size]).attr("width", size).attr("height", size)
    .style("background", "var(--theme-background-alt, #f5f5f5)").style("border-radius", "8px");
  const clipId = `clip-${Math.random().toString(36).slice(2)}`;
  svg.append("clipPath").attr("id", clipId).append("rect").attr("x", x(0)).attr("y", y(1)).attr("width", x(1) - x(0)).attr("height", y(0) - y(1));
  const g = svg.append("g").attr("clip-path", `url(#${clipId})`);
  for (const L of lines) {
    const c = {x: L.r * Math.cos(L.theta), y: L.r * Math.sin(L.theta)}, d = {x: -Math.sin(L.theta), y: Math.cos(L.theta)};
    g.append("line").attr("x1", x(c.x - 3 * d.x)).attr("y1", y(c.y - 3 * d.y)).attr("x2", x(c.x + 3 * d.x)).attr("y2", y(c.y + 3 * d.y))
      .attr("stroke", "steelblue").attr("stroke-opacity", 0.6);
  }
  svg.append("rect").attr("x", x(0)).attr("y", y(1)).attr("width", x(1) - x(0)).attr("height", y(0) - y(1)).attr("fill", "none").attr("stroke", "gray");
  disks.forEach((c) => svg.append("circle").attr("cx", x(c.x)).attr("cy", y(c.y)).attr("r", x(radius) - x(0)).attr("fill", "orangered").attr("fill-opacity", 0.5));
  return row(dual, svg.node(), html`<pre style="align-self:center">${disks.map((c, k) => `lines hitting the ${c.label} disk: ${(100 * rates[k]).toFixed(2)}%`).join("\n")}
(${trials} lines per disk)</pre>`);
})()
```

Fair lines fill the region under ${tex`r_{\max}`} (red) evenly and hit both
disks equally often. Lines through two random points bunch up in
${tex`(r, \theta)`} space and favor the center: they are uniform in a
different measure. Inversion also keeps the samples **stratified**, so try
it before rejection or Metropolis.

## Sampling in WebGPU

Everything so far ran on the CPU. This section ports the same ideas to
shaders. The WGSL is stored in JavaScript strings, so we can discuss each
function on its own. Each demo then joins its strings into one complete
shader, which you can expand and read. Creating the device, pipelines, and
canvases follows Module 04 and runs out of sight.

These strings are JavaScript template literals, so `$` followed by a value in
braces inserts that value into the WGSL text before the GPU compiles it. That
lets the shaders and the host share the image sizes:

```js echo
const starSize = 300;                  // Siemens star canvas, in pixels
const aoWidth = 400, aoHeight = 260;   // ambient occlusion image, in pixels
```

```js
const {device, format: canvasFormat} = await initializeWebGPU(document.createElement("canvas"));   // a blank canvas: each demo adds its own below
const deviceErrorLog = document.createElement("pre");
deviceErrorLog.style.cssText = "display: none; color: #e5484d; background: #2a1214; border: 1px solid #e5484d; border-radius: 6px; padding: 8px 12px; font-size: 12px; white-space: pre-wrap;";
device.addEventListener("uncapturederror", (e) => { deviceErrorLog.textContent += `WebGPU error: ${e.error.message}\n`; deviceErrorLog.style.display = "block"; });
const showShader = (code) => html`<pre><code>${code.trim()}</code></pre>`;
```

```js
deviceErrorLog
```

### Random numbers in a shader

WGSL has no `Math.random()`. Shader invocations run in parallel and cannot
share a generator, so each pixel or vertex must make its own random numbers.
The standard approach is to **hash** values that identify the invocation,
such as its pixel position and the frame number, into a seed. The PCG hash
mixes its input bits so thoroughly that neighboring inputs give unrelated
outputs:

```js echo
const wgslPcg = `
fn pcg(v: u32) -> u32 {
  let state = v * 747796405u + 2891336453u;
  let word = ((state >> ((state >> 28u) + 4u)) ^ state) * 277803737u;
  return (word >> 22u) ^ word;
}`;
```

`rand` then draws ${tex`\xi`} values from the seed. The seed is passed as a
pointer, so each call advances the caller's variable and the next call gets
a new number. An `f32` has a 24-bit mantissa, so we keep 24 bits of the hash
and divide by ${tex`2^{24}`}. The result can never round up to 1.0:

```js echo
const wgslRand = `
fn rand(seed: ptr<function, u32>) -> f32 {
  *seed = pcg(*seed);
  return f32(*seed >> 8u) / 16777216.0;
}`;
const wgslRandom = wgslPcg + wgslRand;
```

### Warping samples in WGSL

The warps from [Choosing Random Points](#choosing-random-points) port
directly to WGSL, starting with a few constants they need:

```js echo
const wgslConstants = `
const PI = 3.14159265;
const X_AXIS = vec3<f32>(1.0, 0.0, 0.0);
const Y_AXIS = vec3<f32>(0.0, 1.0, 0.0);`;
```

The cubic warp needs some care because WGSL has no `cbrt` and `pow` requires a
base that is not negative, so we take the root of `abs(t)` and restore the sign:

```js echo
const wgslSampleCubic = `
fn sampleCubic(xi: f32) -> f32 {                         // p(x) = 3x²/2
  let t = 2.0 * xi - 1.0;
  return sign(t) * pow(abs(t), 1.0 / 3.0);
}`;
```

The disk warp is the same `areaRadius` formula as before, used for points on
a lens or an area light:

```js echo
const wgslSampleDisk = `
fn sampleDisk(xi: vec2<f32>, R: f32) -> vec2<f32> {
  let phi = 2.0 * PI * xi.x;
  let r = R * sqrt(xi.y);
  return vec2<f32>(r * cos(phi), r * sin(phi));
}`;
```

The cosine-weighted hemisphere is that disk lifted onto the hemisphere: the
disk point gives ${tex`x, y`}, and ${tex`z = \sqrt{1 - x^2 - y^2} = \sqrt{1 - \xi_2}`}
puts it on the unit sphere. Its pdf is ${tex`\cos\theta/\pi`}:

```js echo
const wgslSampleCosine = `
fn sampleCosineHemisphere(xi: vec2<f32>) -> vec3<f32> {
  let phi = 2.0 * PI * xi.x;
  let s = sqrt(xi.y);
  return vec3<f32>(cos(phi) * s, sin(phi) * s, sqrt(1.0 - xi.y));
}`;
```

That direction is in local coordinates, with ${tex`z`} along the axis, but
surfaces can face any way. `toWorld` builds an orthonormal basis around the
normal, which plays the role of ${tex`\mathbf w`} and must be unit length. The helper axis `a` only
needs to be not parallel to the normal, so that the cross product is well
defined. WGSL's `select(falseValue, trueValue, condition)` makes that choice:

```js echo
const wgslToWorld = `
fn toWorld(v: vec3<f32>, nrm: vec3<f32>) -> vec3<f32> {
  let a = select(X_AXIS, Y_AXIS, abs(nrm.x) > 0.9);
  let t = normalize(cross(a, nrm));
  let b = cross(nrm, t);
  return v.x * t + v.y * b + v.z * nrm;
}`;
```

Together, these functions form our warp library:

```js echo
const wgslWarps = [wgslConstants, wgslSampleCubic, wgslSampleDisk,
  wgslSampleCosine, wgslToWorld].join("\n");
```

To see these warps run on the GPU, we draw points with **no vertex buffer**:
each vertex computes its own position from its index. The shader needs two
values from the host, which warp to apply and a seed:

```js echo
const wgslWarpParams = `
struct Params { mode: u32, seed: u32 };
@group(0) @binding(0) var<uniform> params: Params;`;
```

We also want the naive disk for comparison:

```js echo
const wgslNaiveDisk = `
fn naiveDisk(xi: vec2<f32>) -> vec2<f32> {
  return xi.y * vec2<f32>(cos(2.0 * PI * xi.x), sin(2.0 * PI * xi.x));
}`;
```

`warpPoint` applies the warp chosen by `mode`. The last case warps ${tex`x`} and
leaves ${tex`y`} uniform, so the density shows up as vertical bands:

```js echo
const wgslWarpPoint = wgslNaiveDisk + `
fn warpPoint(xi: vec2<f32>, mode: u32) -> vec2<f32> {
  if (mode == 0u) { return naiveDisk(xi); }
  if (mode == 1u) { return sampleDisk(xi, 1.0); }
  if (mode == 2u) { return sampleCosineHemisphere(xi).xy; }   // top view
  return vec2<f32>(sampleCubic(xi.x), 2.0 * xi.y - 1.0);
}`;
```

The vertex shader seeds `rand` from the vertex index, draws a canonical pair,
and warps it. Hashing makes consecutive indices unrelated:

```js echo
const wgslWarpVertex = `
@vertex
fn vs_main(@builtin(vertex_index) i: u32) -> @builtin(position) vec4<f32> {
  var seed = pcg(i + pcg(params.seed));
  let xi = vec2<f32>(rand(&seed), rand(&seed));
  return vec4<f32>(0.95 * warpPoint(xi, params.mode), 0.0, 1.0);
}`;
```

The fragment shader only paints each point:

```js echo
const wgslWarpFragment = `
@fragment
fn fs_main() -> @location(0) vec4<f32> {
  return vec4<f32>(0.4, 0.7, 1.0, 1.0);
}`;
```

Joining the strings gives the complete shader:

```js echo
const warpShader = [wgslRandom, wgslWarps, wgslWarpParams, wgslWarpPoint,
  wgslWarpVertex, wgslWarpFragment].join("\n");
```

```js
showShader(warpShader)
```

```js
const warpModule = device.createShaderModule({code: warpShader});
const warpPipeline = device.createRenderPipeline({
  layout: "auto",
  vertex: {module: warpModule, entryPoint: "vs_main"},
  fragment: {module: warpModule, entryPoint: "fs_main", targets: [{format: canvasFormat}]},
  primitive: {topology: "point-list"}
});
const warpUniforms = device.createBuffer({size: 16, usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST});
const warpBindGroup = device.createBindGroup({layout: warpPipeline.getBindGroupLayout(0), entries: [{binding: 0, resource: {buffer: warpUniforms}}]});
const warpCanvas = document.createElement("canvas");
warpCanvas.width = warpCanvas.height = starSize;
warpCanvas.style.borderRadius = "8px";
const {context: warpContext} = await initializeWebGPU(warpCanvas, {device});
const warpNames = ["naive disk: r = ξ₂", "sampleDisk", "sampleCosineHemisphere (top view)", "sampleCubic (x only)"];
```

```js
const warpForm = view(Inputs.form({
  warp: Inputs.select(warpNames, {value: "sampleDisk", label: "warp"}),
  points: Inputs.range([500, 50000], {value: 8000, step: 500, label: "points"})
}));
```

```js
{
  device.queue.writeBuffer(warpUniforms, 0, new Uint32Array([warpNames.indexOf(warpForm.warp), 1, 0, 0]));
  const encoder = device.createCommandEncoder();
  const pass = encoder.beginRenderPass({colorAttachments: [{view: warpContext.getCurrentTexture().createView(), clearValue: {r: 0.08, g: 0.08, b: 0.1, a: 1}, loadOp: "clear", storeOp: "store"}]});
  pass.setPipeline(warpPipeline);
  pass.setBindGroup(0, warpBindGroup);
  pass.draw(warpForm.points);
  pass.end();
  device.queue.submit([encoder.finish()]);
}
```

```js
warpCanvas
```

These are the same warps as before, now running entirely on the GPU. The naive
disk crowds the center. `sampleDisk` and the top view of the cosine hemisphere
look alike because they are the same distribution. `sampleCubic` empties the
middle and piles points toward both sides, matching ${tex`p(x) = \tfrac32x^2`}.

### Stratified pixel samples

Jitter inside the pixel with `side` × `side` strata: each stratum is a
${tex`\tfrac{1}{\text{side}} \times \tfrac{1}{\text{side}}`} cell of the
pixel, with one random point inside. This is
[stratified sampling](#stratified-sampling) applied to a pixel. Our test image
is a **Siemens star**, whose thin spokes alias badly. The function `inside(q)`
is 1 on a spoke and 0 elsewhere, and we will estimate its average over each
pixel:

```js echo
const wgslInside = `
fn inside(p: vec2<f32>) -> f32 {   // Siemens star with 36 spokes
  let d = p - vec2<f32>(${starSize / 2}.0);
  if (length(d) > ${starSize * 0.47}) { return 0.0; }
  return select(0.0, 1.0, fract(atan2(d.y, d.x) / 6.2831853 * 36.0) < 0.5);
}`;
```

The host chooses the grid size and the pattern. Here `pad` only rounds the
struct up to 16 bytes:

```js echo
const wgslStarParams = `
struct Params { side: u32, mode: u32, seed: u32, pad: u32 };
@group(0) @binding(0) var<uniform> params: Params;`;
```

### Quasi-random pixel samples

We will compare jitter with a quasi-random pattern. Hammersley points need the
base-2 radical inverse. The loop in `radicalInverse` mirrored the digits one
at a time, but in base 2 that mirror is a **bit reversal**, which WGSL provides
as `reverseBits`. We keep the top 24 bits, as `rand` did:

```js echo
const wgslHammersley = `
fn hammersley(k: u32, N: u32) -> vec2<f32> {
  return vec2<f32>(f32(k) / f32(N), f32(reverseBits(k) >> 8u) / 16777216.0);
}`;
```

The pattern is deterministic, so every pixel would use the same points, and the
errors would line up into visible patterns. The fix is to shift the shared
pattern by a random offset per pixel, wrapping around with `fract`. This is a
**Cranley–Patterson rotation**.

### Comparing the patterns

A small helper places a point inside the grid cell of sample `k`. The offset
is measured within the cell, from 0 to 1 per axis:

```js echo
const wgslInCell = `
fn inCell(k: u32, offset: vec2<f32>) -> vec2<f32> {
  let cell = vec2<f32>(f32(k % params.side), f32(k / params.side));
  return (cell + offset) / f32(params.side);
}`;
```

`sampleAt` returns the position of sample `k` inside the pixel for each of four
patterns. Compare the first two branches: the regular pattern uses the center
of each cell, and the jittered pattern uses a random spot in it. That one change
replaces the aliasing with noise. The last line is the rotation described above.

```js echo
const wgslSampleAt = `
fn sampleAt(k: u32, rot: vec2<f32>, seed: ptr<function, u32>) -> vec2<f32> {
  let r = vec2<f32>(rand(seed), rand(seed));
  if (params.mode == 0u) { return inCell(k, vec2<f32>(0.5)); }   // regular
  if (params.mode == 1u) { return inCell(k, r); }                // jittered
  if (params.mode == 2u) { return r; }                           // random
  return fract(hammersley(k, params.side * params.side) + rot);
}`;
```

The coverage of a pixel is a Monte Carlo estimate: the average of `inside`
over its ${tex`\text{side}^2`} samples.

```js echo
const wgslCoverage = `
fn coverage(p: vec2<f32>, seed: ptr<function, u32>) -> f32 {
  let N = params.side * params.side;
  let rot = vec2<f32>(rand(seed), rand(seed));
  var sum = 0.0;
  for (var k = 0u; k < N; k++) { sum += inside(p + sampleAt(k, rot, seed)); }
  return sum / f32(N);
}`;
```

To run a shader on every pixel, we draw one triangle large enough to cover the
screen. Both remaining demos use this vertex shader:

```js echo
const wgslFullscreenVertex = `
@vertex
fn vs_main(@builtin(vertex_index) i: u32) -> @builtin(position) vec4<f32> {
  var pos = array<vec2<f32>, 3>(
    vec2<f32>(-1.0, -1.0), vec2<f32>(3.0, -1.0), vec2<f32>(-1.0, 3.0));
  return vec4<f32>(pos[i], 0.0, 1.0);
}`;
```

The fragment shader gives every pixel its own seed by hashing both of its
coordinates. Coverage is a linear quantity, so it is gamma-encoded for display:

```js echo
const wgslStarFragment = `
@fragment
fn fs_main(@builtin(position) frag: vec4<f32>) -> @location(0) vec4<f32> {
  var seed = pcg(u32(frag.x) + pcg(u32(frag.y) + pcg(params.seed)));
  let c = coverage(floor(frag.xy), &seed);
  return vec4<f32>(vec3<f32>(pow(c, 1.0 / 2.2)), 1.0);
}`;
```

Here is the complete shader:

```js echo
const starShader = [wgslRandom, wgslHammersley, wgslStarParams,
  wgslFullscreenVertex, wgslInside, wgslInCell, wgslSampleAt, wgslCoverage,
  wgslStarFragment].join("\n");
```

```js
showShader(starShader)
```

```js
const starModule = device.createShaderModule({code: starShader});
const starPipeline = device.createRenderPipeline({
  layout: "auto",
  vertex: {module: starModule, entryPoint: "vs_main"},
  fragment: {module: starModule, entryPoint: "fs_main", targets: [{format: canvasFormat}]}
});
const starUniforms = device.createBuffer({size: 16, usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST});
const starBindGroup = device.createBindGroup({layout: starPipeline.getBindGroupLayout(0), entries: [{binding: 0, resource: {buffer: starUniforms}}]});
const starCanvas = document.createElement("canvas");
starCanvas.width = starCanvas.height = starSize;
starCanvas.style.borderRadius = "8px";
const {context: starContext} = await initializeWebGPU(starCanvas, {device});
const starZoom = document.createElement("canvas");
starZoom.width = starZoom.height = 240;
starZoom.style.cssText = "border-radius: 8px; image-rendering: pixelated";
```

```js
const starForm = view(Inputs.form({
  side: Inputs.range([1, 8], {value: 1, step: 1, label: "side (side² samples per pixel)"}),
  pattern: Inputs.radio(["regular", "jittered", "random", "Hammersley"], {value: "regular", label: "pattern"})
}));
```

```js
{
  device.queue.writeBuffer(starUniforms, 0, new Uint32Array([starForm.side, ["regular", "jittered", "random", "Hammersley"].indexOf(starForm.pattern), 1, 0]));
  const encoder = device.createCommandEncoder();
  const pass = encoder.beginRenderPass({colorAttachments: [{view: starContext.getCurrentTexture().createView(), clearValue: {r: 0, g: 0, b: 0, a: 1}, loadOp: "clear", storeOp: "store"}]});
  pass.setPipeline(starPipeline);
  pass.setBindGroup(0, starBindGroup);
  pass.draw(3);
  pass.end();
  device.queue.submit([encoder.finish()]);
  // Zoom on the star's center, where the spokes are thinner than a pixel.
  const bitmap = await createImageBitmap(starCanvas, starSize / 2 - 24, starSize / 2 - 24, 48, 48);
  const ctx = starZoom.getContext("2d");
  ctx.imageSmoothingEnabled = false;
  ctx.drawImage(bitmap, 0, 0, 240, 240);
}
```

```js
row(caption(`side = ${starForm.side}, ${starForm.pattern}`, starCanvas), caption("zoom near the center (×5)", starZoom))
```

With one regular sample, the center shows false **moiré** patterns: the
spokes alias into structures that are not there. More regular samples
push the aliasing inward but keep its structure. Jittered, random, and
Hammersley samples turn it into **noise**, and jittered and Hammersley
have less noise than random.

Hardware **MSAA** (`multisample: {count: 4}`) is a render-pipeline feature: a
fixed rotated-grid pattern that antialiases triangle **edges**, shading once
per pixel by default. Shader sampling lets you choose the pattern and shade
every sample.

### A jittered ray through a pixel

To sample a ray-traced image, we need the same idea for rays. Module 10's
`viewingRay(i, j, ...)` takes integer pixels, adds 0.5, and counts ${tex`j`}
up. Sampling needs a ray through **any** point `q` of the image, given in pixel
units with ${tex`y`} growing **down**. `Ray` and `cam` are the ray and camera
from Module 10, and `trace` follows the ray into the scene. All three appear in
the ambient occlusion example below. The `seed` is passed along for random
bounce directions. Unlike Module 10, there is no `+ 0.5` because the jitter
supplies the offset, and the flip of ${tex`y`} is continuous, ${tex`n_y - y`}.

```js echo
const wgslRadiance = `
fn radiance(q: vec2<f32>, seed: ptr<function, u32>) -> vec3<f32> {
  let dims = vec2<f32>(${aoWidth}.0, ${aoHeight}.0);
  let us = cam.l + (cam.r - cam.l) * q.x / dims.x;
  let vs = cam.b + (cam.t - cam.b) * (dims.y - q.y) / dims.y;
  let d = normalize(-cam.dist * cam.w + us * cam.u + vs * cam.v);
  return trace(Ray(cam.e, d), seed);
}`;
```

### Progressive accumulation

One sample per pixel per frame is cheap but noisy. Keeping a **running
mean** in a storage buffer turns successive frames into one estimate:
after ${tex`k + 1`} frames, it holds the mean of ${tex`k + 1`} samples, so
the noise falls as ${tex`1/\sqrt{k + 1}`}. The running mean
${tex`A_k = A_{k-1} + (c_k - A_{k-1})/(k+1)`} never stores a large sum, so
it avoids the precision loss of adding small values to a large total.

Before writing the shader, confirm the formula on the CPU. The running mean
of 4, 2, and 6 should equal their ordinary mean, 4:

```js echo
[4, 2, 6].reduce((A, c, k) => A + (c - A) / (k + 1), 0)
```

On the GPU, the mean lives in a storage buffer, `accum`, with one `vec4` per
pixel holding ${tex`A_k`}. The shader also reads four values from the host. `frame` drives the running mean,
`seed` drives the random numbers, and `mode` and `rays` belong to the ambient
occlusion example:

```js echo
const wgslAoParams = `
struct Params { frame: u32, mode: u32, rays: u32, seed: u32 };
@group(0) @binding(0) var<uniform> params: Params;
@group(0) @binding(1) var<storage, read_write> accum: array<vec4<f32>>;`;
```

The update is the same formula. Frame 0 overwrites the old value instead of
blending with it, so setting the frame back to 0 starts over and also clears
any old NaNs:

```js echo
const wgslUpdateMean = `
fn updateMean(i: u32, c: vec4<f32>) {
  if (params.frame == 0u) { accum[i] = c; }
  else { accum[i] += (c - accum[i]) / f32(params.frame + 1u); }
}`;
```

A compute shader runs one invocation per pixel. Each one seeds its random
stream from the pixel and frame, takes one jittered sample with `radiance`, and
folds it into the mean. `id` holds the pixel's coordinates. The host dispatches
enough 8 × 8 workgroups to cover the image, which can overshoot the edge, so
the bounds check skips those extra invocations:

```js echo
const wgslComputeMain = `
@compute @workgroup_size(8, 8)
fn main(@builtin(global_invocation_id) id: vec3<u32>) {
  if (id.x >= ${aoWidth}u || id.y >= ${aoHeight}u) { return; }
  var seed = pcg(id.x + pcg(id.y + pcg(params.seed)));
  let q = vec2<f32>(id.xy) + vec2<f32>(rand(&seed), rand(&seed));
  updateMean(id.y * ${aoWidth}u + id.x, vec4<f32>(radiance(q, &seed), 1.0));
}`;
```

A second pass displays the result. It reads the same buffer under the name
`image`, then clamps and gamma-encodes each pixel for the screen:

```js echo
const wgslAoDisplay = `
@group(0) @binding(1) var<storage, read> image: array<vec4<f32>>;
@fragment
fn fs_main(@builtin(position) frag: vec4<f32>) -> @location(0) vec4<f32> {
  let c = image[u32(frag.y) * ${aoWidth}u + u32(frag.x)];
  let shown = clamp(c.rgb, vec3<f32>(0.0), vec3<f32>(1.0));
  return vec4<f32>(pow(shown, vec3<f32>(1.0 / 2.2)), 1.0);
}`;
```

The compute entry point writes the buffer as `read_write`, and the display
entry point reads it as `read`. Each declares its own variable at binding 1,
which WGSL allows because no single entry point uses both.

Module 10 let WebGPU infer its layouts with `layout: "auto"`. That would also
work here, but writing the two layouts out makes the two views of the same
buffer explicit:

```js echo
const aoComputeLayout = device.createBindGroupLayout({entries: [
  {binding: 0, visibility: GPUShaderStage.COMPUTE,
   buffer: {type: "uniform"}},
  {binding: 1, visibility: GPUShaderStage.COMPUTE,
   buffer: {type: "storage"}}
]});
```

```js echo
const aoDisplayLayout = device.createBindGroupLayout({entries: [
  {binding: 1, visibility: GPUShaderStage.FRAGMENT,
   buffer: {type: "read-only-storage"}}
]});
```

The storage buffer holds one `vec4` (16 bytes) per pixel, and the uniform buffer
holds the four parameters. The buffer stays in floating point; only the displayed
copy is clamped to 8 bits.

```js echo
const aoAccum = device.createBuffer({
  size: aoWidth * aoHeight * 16, usage: GPUBufferUsage.STORAGE
});
const aoParams = device.createBuffer({
  size: 16, usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST
});
```

Set the frame back to 0 when the camera, scene, or size changes, and recreate
the buffer and bind groups when the size changes.

```js
const aoComputeBindGroup = device.createBindGroup({layout: aoComputeLayout, entries: [
  {binding: 0, resource: {buffer: aoParams}}, {binding: 1, resource: {buffer: aoAccum}}]});
const aoDisplayBindGroup = device.createBindGroup({layout: aoDisplayLayout, entries: [{binding: 1, resource: {buffer: aoAccum}}]});
```

### Example: Ambient occlusion

**Ambient occlusion** is the visible fraction of the hemisphere
${tex`\Omega`} around the normal ${tex`\mathbf n`}, weighted by
${tex`\cos\theta`}. Here ${tex`\text{vis}(\omega) = 1`} if a ray in
direction ${tex`\omega`} escapes the scene and 0 if it hits something:

${tex.block`AO = \frac1\pi\int_\Omega \text{vis}(\omega)\cos\theta\,d\omega \qquad \Big(\textstyle\int_\Omega \cos\theta\, d\omega = \pi\Big)`}

With **cosine-weighted** directions (${tex`p = \cos\theta/\pi`}), the cosine
cancels in ${tex`g/p`}, so the estimator is just the fraction of rays that
escape. With **uniform** directions (${tex`p = 1/2\pi`}), each sample is
${tex`2\,\text{vis}(\omega)\cos\theta`}, which varies more.

A compute shader puts every piece together. The camera, ground plane, and
sphere intersections come straight from Module 10, so that code is here for
reference and collapsed. One detail matters later: `intersect` starts with
`t = 1e30` as a "nothing hit yet" value, so a result of at least `1e29` means
the ray missed everything.

```js echo
const wgslScene = `
struct Ray { o: vec3<f32>, d: vec3<f32> };
struct Camera {
  e: vec3<f32>, u: vec3<f32>, v: vec3<f32>, w: vec3<f32>,
  l: f32, r: f32, b: f32, t: f32, dist: f32
};

const camE = vec3<f32>(0.0, 1.9, 4.2);
const camW = normalize(camE - vec3<f32>(0.0, 0.5, 0.0));
const camU = normalize(cross(vec3<f32>(0.0, 1.0, 0.0), camW));
const cam = Camera(
  camE, camU, cross(camW, camU), camW,
  ${-0.55 * aoWidth / aoHeight}, ${0.55 * aoWidth / aoHeight},
  -0.55, 0.55, 1.0);

const SPHERES = array<vec4<f32>, 4>(   // center xyz, radius
  vec4<f32>(0.0, 1.0, 0.0, 1.0), vec4<f32>(-1.7, 0.5, 0.7, 0.5),
  vec4<f32>(1.6, 0.7, -0.5, 0.7), vec4<f32>(0.9, 0.25, 1.3, 0.25));

struct Hit { t: f32, n: vec3<f32> };

fn intersect(o: vec3<f32>, d: vec3<f32>) -> Hit {
  var best = Hit(1e30, vec3<f32>(0.0));
  if (d.y < 0.0) {   // ground plane y = 0
    let t = -o.y / d.y;
    if (t > 1e-4) { best = Hit(t, vec3<f32>(0.0, 1.0, 0.0)); }
  }
  for (var i = 0; i < 4; i++) {
    let s = SPHERES[i];
    let oc = o - s.xyz;
    let b = dot(oc, d);
    let disc = b * b - (dot(oc, oc) - s.w * s.w);
    if (disc > 0.0) {
      let t = -b - sqrt(disc);
      if (t > 1e-4 && t < best.t) {
        best = Hit(t, normalize(o + t * d - s.xyz));
      }
    }
  }
  return best;
}

// Module 10's shadow test, with t1 = ∞
fn occluded(o: vec3<f32>, d: vec3<f32>) -> bool {
  return intersect(o, d).t < 1e29;
}`;
```

Now the sampling. `sampleDirection` returns a local direction in `xyz`, and in
`w` the value of ${tex`g/p`} for a visible direction. The uniform case draws
${tex`\cos\theta = \xi_2`} (Archimedes' result that height on a sphere is
uniform), and its `w` is ${tex`(\cos\theta/\pi) / (1/2\pi) = 2\cos\theta`}.

```js echo
const wgslSampleDirection = `
fn sampleDirection(xi: vec2<f32>, mode: u32) -> vec4<f32> {
  if (mode == 0u) { return vec4<f32>(sampleCosineHemisphere(xi), 1.0); }
  let phi = 2.0 * PI * xi.x;
  let s = sqrt(1.0 - xi.y * xi.y);
  return vec4<f32>(cos(phi) * s, sin(phi) * s, xi.y, 2.0 * xi.y);
}`;
```

One AO sample uses three earlier ideas. It draws a canonical pair, warps it to
a local direction, and rotates it around the normal with `toWorld`. Then it
fires a shadow ray from just above the surface, the small offset that avoids
hitting the surface itself. An occluded ray scores 0, and a visible one scores
its ${tex`g/p`}:

```js echo
const wgslAoSample = `
fn aoSample(pos: vec3<f32>, n: vec3<f32>, seed: ptr<function, u32>) -> f32 {
  let s = sampleDirection(vec2<f32>(rand(seed), rand(seed)), params.mode);
  let d = toWorld(s.xyz, n);
  return select(s.w, 0.0, occluded(pos + 1e-3 * n, d));
}`;
```

Averaging `rays` of those samples at one point is the Monte Carlo estimator once
more, now with a visibility integrand:

```js echo
const wgslAverageAo = `
fn averageAo(pos: vec3<f32>, n: vec3<f32>, seed: ptr<function, u32>) -> f32 {
  var open = 0.0;
  for (var k = 0u; k < params.rays; k++) { open += aoSample(pos, n, seed); }
  return open / f32(params.rays);
}`;
```

`trace` finds the first hit from the camera and estimates AO at that point. A
ray that misses everything sees the light gray background:

```js echo
const wgslTrace = `
fn trace(ray: Ray, seed: ptr<function, u32>) -> vec3<f32> {
  let hit = intersect(ray.o, ray.d);
  if (hit.t >= 1e29) { return vec3<f32>(0.75); }
  return vec3<f32>(averageAo(ray.o + hit.t * ray.d, hit.n, seed));
}`;
```

All the pieces now join into one shader, which holds both the compute entry
point and the display entry points:

```js echo
const aoShader = [wgslRandom, wgslWarps, wgslAoParams, wgslScene,
  wgslRadiance, wgslSampleDirection, wgslAoSample, wgslAverageAo, wgslTrace,
  wgslUpdateMean, wgslComputeMain, wgslFullscreenVertex, wgslAoDisplay
].join("\n");
```

```js
showShader(aoShader)
```

```js
const aoModule = device.createShaderModule({code: aoShader});
const aoComputePipeline = device.createComputePipeline({
  layout: device.createPipelineLayout({bindGroupLayouts: [aoComputeLayout]}),
  compute: {module: aoModule, entryPoint: "main"}
});
const aoDisplayPipeline = device.createRenderPipeline({
  layout: device.createPipelineLayout({bindGroupLayouts: [aoDisplayLayout]}),
  vertex: {module: aoModule, entryPoint: "vs_main"},
  fragment: {module: aoModule, entryPoint: "fs_main", targets: [{format: canvasFormat}]}
});
const aoCanvas = document.createElement("canvas");
aoCanvas.width = aoWidth;
aoCanvas.height = aoHeight;
aoCanvas.style.borderRadius = "8px";
const {context: aoContext} = await initializeWebGPU(aoCanvas, {device});
const aoStatus = html`<pre style="margin:4px 0"></pre>`;
```

On the host side, one frame has two passes in a single command encoder. The
compute pass adds one sample per pixel, and the render pass shows the running
mean. `aoComputePipeline`, `aoDisplayPipeline`, and their bind groups are built
from the shader and layouts above in the usual way.

```js echo
function renderAoFrame(params) {
  device.queue.writeBuffer(aoParams, 0, params);
  const encoder = device.createCommandEncoder();
  accumulatePass(encoder);
  displayPass(encoder);
  device.queue.submit([encoder.finish()]);
}
```

The compute pass is where the workgroup count comes from: each workgroup covers
8 × 8 pixels, so we round up to cover the whole image.

```js echo
function accumulatePass(encoder) {
  const pass = encoder.beginComputePass();
  pass.setPipeline(aoComputePipeline);
  pass.setBindGroup(0, aoComputeBindGroup);
  pass.dispatchWorkgroups(Math.ceil(aoWidth / 8), Math.ceil(aoHeight / 8));
  pass.end();
}
```

The render pass draws the full-screen triangle:

```js echo
function displayPass(encoder) {
  const target = aoContext.getCurrentTexture().createView();
  const pass = encoder.beginRenderPass({
    colorAttachments: [{view: target, loadOp: "clear", storeOp: "store"}]
  });
  pass.setPipeline(aoDisplayPipeline);
  pass.setBindGroup(0, aoDisplayBindGroup);
  pass.draw(3);
  pass.end();
}
```

Each frame, the host fills in the four uniform values. The seed changes **every**
frame. If it stayed the same, each frame would repeat the same samples and the
image would never improve.

```js echo
const aoParamsFor = (form, frame, total) => new Uint32Array([
  frame,                                             // params.frame
  form.mode === "cosine-weighted" ? 0 : 1,           // params.mode
  form.rays,                                         // params.rays
  total + 1                                          // params.seed
]);
```

The frame loop ties this together, with two counters. `total` counts every
frame drawn and supplies the seed. `frame` counts the samples in the mean, and
with accumulation off it stays 0, so each frame replaces the mean. Observable
reruns this cell when a control below changes, which restarts the counters, and
`invalidation` stops the old loop.

```js echo
{
  let frame = 0, total = 0, running = true;
  invalidation.then(() => (running = false));
  function step() {
    if (!running || total >= aoForm.maxFrames) return;
    renderAoFrame(aoParamsFor(aoForm, frame, total));
    total++;
    if (aoForm.accumulate) frame++;
    aoStatus.textContent = aoForm.accumulate
      ? `${frame} samples per pixel (noise ∝ 1/√${frame})`
      : `1 sample per pixel, new seed each frame`;
    requestAnimationFrame(step);
  }
  step();
}
```

```js
const aoForm = view(Inputs.form({
  mode: Inputs.radio(["cosine-weighted", "uniform hemisphere"], {value: "cosine-weighted", label: "AO directions"}),
  rays: Inputs.range([1, 16], {value: 1, step: 1, label: "AO rays per sample (N)"}),
  accumulate: Inputs.toggle({value: true, label: "accumulate frames"}),
  maxFrames: Inputs.range([1, 1024], {value: 256, step: 1, label: "stop after (frames)"})
}));
```

```js
html`<div>${aoCanvas}${aoStatus}</div>`
```

Things to try:

- Turn **accumulate** off: each frame is a fresh one-sample estimate, and
  the noise flickers. Turned back on, it shrinks as
  ${tex`1/\sqrt{\text{frame}}`}: each halving takes four times as many
  frames.
- Compare **uniform** with **cosine-weighted** directions at the same
  frame count (set "stop after" to 16). Both converge to the same image
  (unbiased), but uniform is noisier because its ${tex`g/p`} varies.
- Raise **N**: 16 rays in one frame give about the same AO noise as one ray
  over 16 frames, at the cost of a slower frame.

## Check Your Understanding

1. Why do "random points in a square" chosen by random radius and angle give a different average of ${tex`x^2`}?
2. What is a fair measure for lines in normal coordinates, and how can you test it? (See *Example: Fair Random Lines*.)
3. If ${tex`x`} and ${tex`y`} are correlated, does ${tex`E(x + y) = E(x) + E(y)`}? Does ${tex`V(x + y) = V(x) + V(y)`}?
4. A Monte Carlo estimate has RMS error 0.04 with 100 samples. About how many samples give 0.01?
5. Why is ${tex`p = x/8`} perfect for ${tex`\int_0^4 x\,dx`}, and why can't you use that idea in general?
6. Derive the sampling formula for ${tex`p(x) = 2x`} on ${tex`[0,1]`}.
7. Why is ${tex`r = R\xi_2`} wrong for a uniform disk?
8. With cosine-weighted directions, why is each AO sample just 0 or 1?
9. Give one advantage of inversion over rejection, and one situation where Metropolis is the only option.
10. Why is the ${tex`(\phi, b)`} measure ${tex`d\phi\,db`} unfair for lines, and what fixes it?
11. Why shift the shared Hammersley points by a random offset in each pixel?

<details>
<summary>Answers</summary>

1. That method is uniform in ${tex`(r, \phi)`}, which is a different measure from area: it crowds points toward the center.
2. ${tex`dr\,d\theta`}. Count lines hitting small equal disks in different places: the rates should match.
3. Yes, expectation is always linear. Not in general: variances add only when the variables are uncorrelated, which independence guarantees.
4. ${tex`100 \times 4^2 = 1600`}.
5. ${tex`g/p = 8`} is constant, so the variance is zero. Building ${tex`p = g/I`} requires knowing ${tex`I`}, which is what you wanted to compute.
6. ${tex`P(x) = x^2`}, so ${tex`x = \sqrt\xi`}.
7. The area of a ring grows with ${tex`r`}, so equal steps in ${tex`r`} put too many points near the center. The area-preserving map is ${tex`r = R\sqrt{\xi_2}`}.
8. The ${tex`\cos\theta/\pi`} in the integrand cancels the pdf, leaving ${tex`\text{vis}(\omega)`}.
9. Inversion keeps stratification and wastes no samples. Metropolis works when you can evaluate ${tex`f`} but cannot integrate or invert it, such as light-path space.
10. A bundle of width ${tex`w`} at angle ${tex`\phi`} spans ${tex`w/\cos\phi`} of intercept, so steep bundles get too much weight. The factor ${tex`\cos\phi`} cancels this.
11. Without the shift, every pixel uses the same points, and the errors line up into visible patterns.

</details>

## Common Pitfalls

- **Changing the measure by accident**, for example uniform ${tex`r`}
  instead of uniform area.
- **Forgetting to divide by ${tex`p`}**, or using a ${tex`p`} that is zero
  where ${tex`g`} is not.
- **Confusing variance with bias.** More samples reduce variance, never
  bias.
- **Using a poorly matched importance density**, which is worse than
  uniform.
- **Breaking stratification** with rejection, or by using the same random
  stream for two dimensions.
- **Reusing one GPU seed for every pixel**, which gives structured
  patterns instead of noise.
- **Forgetting to reset progressive accumulation** when the view changes.

## Summary

- **Measures** turn length and area into integrals, and averages depend on
  the measure chosen.
- **Probability:** pdfs, expected value (linear even for correlated
  variables), variance (additive only for uncorrelated ones), and the law
  of large numbers.
- **Monte Carlo:** ${tex`\int g \approx \frac1N\sum g(\mathbf x_i)/p(\mathbf x_i)`}
  with error ${tex`\propto 1/\sqrt N`}. Importance sampling,
  stratification, and quasi-random points reduce the variance.
- **Choosing points:** function inversion (disk: ${tex`r = R\sqrt\xi`};
  ${tex`\cos^n`} hemisphere), rejection, and Metropolis.
- **Fair random lines:** the fair measure is ${tex`dr\,d\theta`} in normal
  coordinates; sample uniformly under ${tex`r_{\max}(\theta)`} by inversion.
- **WebGPU:** hash-based random numbers, warping functions in WGSL, a ray
  through any point of a pixel, jittered or Hammersley pixel samples, and
  progressive accumulation in a compute shader, applied to ambient
  occlusion.
