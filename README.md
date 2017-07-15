# 3D Finite-Strain Simulation

R program that simulates and visualizes **3D finite-strain deformation of an
initially isotropic (spherical) rock body**, rendering the deformed strain
ellipsoid interactively and as animated 3D output.

Written during **NSERC-funded undergraduate structural-geology research** at the
University of Alberta (Waldron Lab, 2017).

## Attribution

This is an **R translation and extension of John Waldron's isotropic
rock-forming script.** The original algorithm and method are John Waldron's
(University of Alberta); my contribution was porting it to R and building the
3D visualization workflow. Published here with that attribution as a record of
the research work.

## What it does

- Takes a set of points defining an initially isotropic body and applies a
  finite-strain transformation to produce the deformed geometry.
- Renders the result interactively in 3D with `rgl`, and exports a spinning
  animation (`magick`) for figures and presentations.

## Layout

| Path | Contents |
|------|----------|
| `R/3D_Rock_Creator.R` | The finite-strain simulation and 3D visualization script |

> **Archival note:** Original 2017 research code, preserved as written. Input
> paths and data files are hard-coded to the original research environment, so
> it is published as a record of the method rather than a turnkey tool.

## Tech

R — `rgl` (3D rendering), `magick` (animation), `ggplot2`, `grDevices`, `plyr`.
