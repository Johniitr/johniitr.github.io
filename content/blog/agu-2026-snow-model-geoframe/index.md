---
title: "A New Snow/Permafrost Integrated Model for GEOframe"
summary: "GEOtop's physically based multilayer snow model now runs in GEOframe, solved in a single column with the freezing soil of WHETGEO-1D. To be presented at AGU 2026."
authors:
  - admin
tags:
  - Snow
  - Permafrost
  - Freezing Soil
  - GEOframe
  - GEOtop
  - AGU
categories:
  - Research
date: 2026-12-02

# Cover (featured.png): the sketch of the title slide of the talk, on its dark ground, with the title beside it.
image:
  alt: "Banner of the talk: a mountain covered by a grid of polygons with snow above the snow line; one polygon is opened into a column in which the snowpack of GEOtop lies on the freezing soil of WHETGEO-1D, solved with one heat equation."
  caption: "The component in one sketch: one polygon of the grid opened into a column, the snowpack of GEOtop on the freezing soil of WHETGEO-1D, solved with one heat equation. Sketch © 2026 John Mohd Wani."
  focal_point: "Center"
---

GEOframe has so far represented snowmelt with a temperature-index approach (Formetta et al., 2014). It is computationally efficient,
but it does not resolve the surface energy balance or the internal state of the snowpack, and it carries no
information on the ground below. For permafrost and seasonally frozen ground this is a limitation, because the
snow cover controls the heat exchange between the atmosphere and the soil.

At AGU 2026 (talk C41A-03, 10 December) Riccardo Rigon presents **GEOframe-SnowEB**, a component that brings
the physically based multilayer snowpack of [GEOtop](https://github.com/geotopmodel/geotop) (Endrizzi et al., 2014) into
[GEOframe](https://github.com/geoframecomponents). It is joint work of WaterJade SRL and the University of Trento.
My contribution is the testing.

## One column, one heat equation

Snow cells are stacked on the soil cells of WHETGEO-1D (Tubini and Rigon, 2022), and the heat equation is solved once for the whole
column. The snow–soil interface is an internal face of the discretisation, not a coupling between two models.

The prognostic variable is the internal energy of each cell; temperature and ice content are diagnosed from
it. The nonlinear system is solved with the nested Newton method (Casulli and Zanolli, 2010), which converges
through the phase change at any time step (Tubini et al., 2021). Energy and mass are therefore conserved to the tolerance of the
solver.

## Two configurations

The component runs in two configurations. *Fidelity* reproduces every option of GEOtop 3.0 and serves
verification only. *Recommended* updates five parameterisations, among them the thermal conductivity of snow
and the penetration of shortwave radiation into the pack.

## Snow, water and ice in one run

The new component also simulates the liquid water and the ice in the ground, by solving Richards' equation for freezing soil. At the permafrost borehole NTGS1, near Inuvik in Arctic Canada, the simulated active layer is 0.5 to 0.7 m thick. During freeze-back in autumn 2021 the soil between 0.1 and 0.4 m depth stays at 0 °C for two to seven weeks: the zero curtain.

<figure>
  <a href="water-state.png" target="_blank" rel="noopener"><img src="water-state.png" alt="Four panels of model output at NTGS1, September 2020 to September 2022: snow water equivalent, liquid water in the snowpack, ice in the ground with the 0 °C isotherm, and the water of each soil cell."><span class="vh" data-pagefind-ignore> (opens the full-size figure in a new tab)</span></a>
  <figcaption>Snow, water and ice in one run at NTGS1, September 2020 to September 2022: (a) snow water equivalent, (b) liquid water in the snowpack, (c) ice in the ground with the 0 °C isotherm, (d) soil water. Model output (recommended configuration, ERA5 forcing). Site data: S. Gruber and the Government of the Northwest Territories, Canada. Figure © 2026 John Mohd Wani.</figcaption>
</figure>

## Verification and evaluation

Set as GEOtop, the component reproduces GEOtop 3.0 at two permafrost boreholes in Arctic Canada: between 0.1
and 4 m depth the mean difference in soil temperature is at most 0.13 K. Against snow depth observed at four
stations in the eastern Italian Alps its error is lower than that of GEOtop 3.0, but in both models the snow
disappears too early. The energy balance of the melt season is the open problem.

## Next

The component is currently a single column. The next step is one column on every polygon of GEOframe's
unstructured grid, so that the same basin can be simulated with the temperature index and with the energy
balance and the two compared directly.

<figure>
  <img src="sketch_polygons.png" alt="Sketch: on the left, today's single column, with the snowpack of GEOtop on the freezing soil of WHETGEO-1D under one heat equation; an arrow leads to a grid of polygons on the right, each with its own small snow and soil column.">
  <figcaption>Today one column; next, one column on every polygon of GEOframe's unstructured grid. Sketch © 2026 John Mohd Wani.</figcaption>
</figure>

## Material

- Slides of the talk: [osf.io/b3yhj](https://osf.io/b3yhj/files/4fe83) (CC BY 4.0)
- Prototype: [waterjade-srl/WHETGEO-1D, branch geo2geo](https://github.com/waterjade-srl/WHETGEO-1D/tree/geo2geo)
- GEOframe components: [github.com/geoframecomponents](https://github.com/geoframecomponents)
- Riccardo Rigon's post on [AboutHydrology](https://abouthydrology.blogspot.com/2026/12/a-new-snowpermafrost-integrated-mode.html)

*R. Rigon, M. Tavonatti, J. M. Wani, S. Tasin, L. Bonaldo, G. Roati and M. Dall'Amico, "A Physically Based
Multilayer Snow Model for GEOframe Modelling System", AGU 2026, C41A-03, San Francisco, 10 December 2026.*

## Acknowledgements

Borehole data: Stephan Gruber and the Government of the Northwest Territories, Canada. Station data: the regional network of Friuli Venezia Giulia. Reanalyses: ERA5 (Copernicus Climate Change Service) and JRA-3Q (Japan Meteorological Agency). The model is built on GEOtop, by Stefano Endrizzi, and on WHETGEO-1D, by Niccolò Tubini. Funding: the “SPACE IT UP” project, ASI contract no. 2024-5-E.0, CUP master no. I53D24000060005, SAP fund no. 000040104905, and the project *Aggiornamento e sviluppo avanzato del sistema modellistico GEOframe e implementazione del sistema sul territorio del Distretto del Fiume Po*.

## References

- Casulli, V., Zanolli, P. (2010). A nested Newton-type algorithm for finite volume methods solving Richards' equation in mixed form. *SIAM J. Sci. Comput.*, 32, 2255–2273. [DOI](https://doi.org/10.1137/100786320)
- Endrizzi, S., Gruber, S., Dall'Amico, M., Rigon, R. (2014). GEOtop 2.0: simulating the combined energy and water balance at and below the land surface accounting for soil freezing, snow cover and terrain effects. *Geosci. Model Dev.*, 7, 2831–2857. [DOI](https://doi.org/10.5194/gmd-7-2831-2014)
- Formetta, G., Kampf, S. K., David, O., Rigon, R. (2014). Snow water equivalent modeling components in NewAge-JGrass. *Geosci. Model Dev.*, 7, 725–736. [DOI](https://doi.org/10.5194/gmd-7-725-2014)
- Tubini, N., Gruber, S., Rigon, R. (2021). A method for solving heat transfer with phase change in ice or soil that allows for large time steps while guaranteeing energy conservation. *The Cryosphere*, 15, 2541–2568. [DOI](https://doi.org/10.5194/tc-15-2541-2021)
- Tubini, N., Rigon, R. (2022). Implementing the Water, HEat and Transport model in GEOframe (WHETGEO-1D v.1.0): algorithms, informatics, design patterns, open science features, and 1D deployment. *Geosci. Model Dev.*, 15, 75–104. [DOI](https://doi.org/10.5194/gmd-15-75-2022)
