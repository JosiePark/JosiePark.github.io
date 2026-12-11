---
layout: archive
title: "PhD research"
permalink: /phd/
author_profile: true
---

{% include base_path %}

## Lagrangian Transport in an Idealised Oceanic Meandering Jet

*PhD in Applied Mathematics, Imperial College London (Mathematics of Planet Earth CDT), 2016 – 2020. Supervised by Prof. Pavel Berloff.*

[Download thesis here](http://josiepark.github.io/files/thesis.pdf)

### The question

Strong ocean currents like the Gulf Stream carry huge amounts of heat around the planet. Along the way, they are constantly stirred by eddies: swirling patches of water tens of kilometres across. These eddies control how heat, carbon and nutrients leak across the current. That matters for the climate, but climate models run on grids too coarse to see the eddies at all.

Climate models therefore have to approximate the effect of eddies, which is called *parameterising* them. The standard approximation is simple: assume eddies spread material like diffusion, equally in every direction. My PhD asked whether that assumption holds inside a meandering jet, and, if it doesn't, what could replace it.

### At a glance

* **A new numerical solver for transport.** I built a particle-tracking solver with a new interpolation scheme. It was more accurate than the alternative scheme and roughly 14–33× faster.
* **The standard assumption fails.** Spreading is strongly directional and not diffusive. The jet core acts as a partial barrier to mixing.
* **A new metric.** I designed a flow-based dispersion measure that reveals structure at the jet core which standard statistics blur out.
* **Dimensionality reduction explains half the picture.** EOF analysis (PCA) showed that one family of waves drives most of the transport along the jet.
* **The other half needs a stochastic model.** Transport across the jet depends on small-scale variability, so it has to be modelled statistically, not deterministically.

---

### 1. Building a virtual ocean

Real ocean measurements are sparse, so I started by simulating the ocean. I ran a two-layer quasi-geostrophic ocean model, written in Fortran, on Imperial's high-performance computing clusters. Changing a single parameter, bottom friction, produced two different kinds of jet. In the *coherent* jet, the current stays tight and meanders gently. In the *latent* jet, it breaks up and sheds eddies.

<figure>
  <img src="../images/phd/two-jets.png" alt="Snapshots of potential vorticity for the coherent and latent jets">
  <figcaption>Snapshots of the simulated flow (potential vorticity anomaly, top layer). The coherent jet (left) holds together, while the latent jet (right) breaks up and sheds vortices.</figcaption>
</figure>

### 2. Building the tools: a new particle-tracking solver

To measure transport, I needed to release virtual particles into the simulated flow and follow them. That meant estimating the velocity at every particle's position between grid points, and doing it accurately enough to follow particles for thousands of days.

I derived two new interpolation schemes. Both exploit a property of the equations: the flow is non-divergent, so the velocity can be found by differentiating a smooth fit to the *stream function*. I implemented both in Fortran and tested them against flows with known exact solutions. I also profiled their run time for up to 250,000 particles. The simpler "2D-cubic" scheme won on both counts. It was more accurate in the jet, and 14–33× faster because it avoids an expensive matrix inversion. Switching the time stepping from Euler to fourth-order Runge–Kutta improved accuracy dramatically.

<figure>
  <img src="../images/phd/solver-validation.png" alt="Particle trajectories from two interpolation schemes compared with the exact solution">
  <figcaption>Validating the solver: one particle followed for 1,000 days through a test flow with a known exact solution. The two new interpolation schemes (left and centre) are compared with the exact result (right).</figcaption>
</figure>

### 3. Watching particles spread, and the assumption breaking

With the solver in place, I released particles in 10 bands across the domain: 5,000 particles per band, released nine separate times, 200 days apart, and each followed for 1,000 days. Averaging over the releases removed any dependence on when the particles started. From these trajectories I computed the standard transport statistics: dispersion, autocorrelation functions, decorrelation time scales and diffusivities.

The picture was clear. Along the jet, particles spread *faster* than diffusion predicts. Across the jet, they spread *more slowly*, because eddies trap them and the jet core acts as a barrier. The "diffusive and equal in every direction" assumption does not hold.

<figure>
  <img src="../images/phd/particle-spreading.png" alt="Particles released on the jet core spreading over 150 days in the coherent and latent jets">
  <figcaption>Particles released on the jet core, shown after 0, 50, 100 and 150 days. In the coherent jet (left), particles stay close to the jet. In the latent jet (right), a shed vortex carries a cloud of particles away.</figcaption>
</figure>

Standard statistics also had a weakness: they average over fixed bands, so they blur the meandering jet. I designed a new **flow-based dispersion measure**. It groups particles by potential vorticity, a property that follows the jet, instead of by fixed position. This sharpened the statistics and revealed a diffusivity peak at the jet core that the standard approach missed.

### 4. Finding the patterns that matter: EOF / PCA

Next, I asked *which parts* of the flow actually drive the transport. I decomposed the flow into Empirical Orthogonal Functions (EOFs), the climate-science name for Principal Component Analysis. The full 512 × 512 grid made the covariance matrix too large to compute, so I downsampled it to 128 × 128 and interpolated the modes back to full resolution. The first 10 modes explain about 90% of the variance.

<figure>
  <img src="../images/phd/eof-variance.png" alt="Cumulative variance explained by the first 20 EOF modes">
  <figcaption>Cumulative variance explained by the first 20 EOF modes, for the coherent jet (left) and the latent jet (right).</figcaption>
</figure>

<figure>
  <img src="../images/phd/eof-modes.png" alt="The first 10 EOF spatial patterns for the coherent jet">
  <figcaption>The first 10 EOF patterns for the coherent jet. They include travelling waves (modes 1–4), zonal flows (modes 5–6), oscillations (modes 7–8) and alternating jets (modes 9–10).</figcaption>
</figure>

I rebuilt the flow from different subsets of modes, and removed individual modes, to measure each pattern's contribution to transport. This was effectively a feature-importance study. One pair of travelling waves (modes 1 and 2) explained most of the transport *along* the jet. I then built a synthetic model from that pattern alone, and showed that its effect behaves like a Stokes' drift.

Transport *across* the jet was different. Even 20 modes did not capture it. It depends on small-scale variability that no compact, deterministic description reproduces.

### 5. Modelling the randomness: stochastic models

If cross-jet transport can't be described deterministically, it has to be modelled statistically. I built and calibrated a hierarchy of Lagrangian stochastic models from the simulated data: a random walk (Markov-0), a random flight (Markov-1) and a Markov-1 model with looping, which adds a cross-correlation term. I then validated each one against the full simulation.

The validation showed that *how* parameters are estimated matters. Estimating diffusivity from dispersion and estimating it from velocity statistics gave noticeably different results. Markov-1 captured along-jet spreading well, but no model reproduced the trapped, slow spreading across the jet. That points to at least a second-order Markov model.

<figure>
  <img src="../images/phd/markov-model.png" alt="Cross-jet dispersion from the full simulation compared with two Markov-1 models">
  <figcaption>Cross-jet dispersion over 1,000 days in two bands of the latent jet. The full simulation (blue) is compared with a Markov-1 model calibrated two ways (red and green). Neither calibration captures the fast initial spread followed by slow growth.</figcaption>
</figure>

### What it showed

Eddy transport in ocean jets is directional and not diffusive, so the standard approximation is the wrong tool. Along the jet, transport can be explained by a simple mechanism found through dimensionality reduction. Across the jet, it calls for a higher-order stochastic model.

---

### Data science skills from my PhD

* **Numerical methods and algorithm development:** I designed, implemented and benchmarked new interpolation and time-integration schemes, validating them against analytical solutions and profiling them for speed.
* **Dimensionality reduction:** I applied EOF analysis (PCA) to high-dimensional spatio-temporal data, chose how many modes to keep, and tested how much each mode contributes.
* **Stochastic modelling:** I built, calibrated and validated a hierarchy of Markov models, and compared different ways of estimating their parameters.
* **Statistical analysis at scale:** I computed ensemble statistics over hundreds of thousands of simulated trajectories, and designed metrics and experiments to isolate the effects I was interested in.
* **High-performance computing and software:** I ran a large Fortran ocean model on HPC clusters, wrote the particle-tracking model, and helped modularise the shared research codebase so other researchers could maintain and use it more easily.
