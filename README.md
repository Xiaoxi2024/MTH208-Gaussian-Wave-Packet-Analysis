# Approximation Methods for Gaussian Wave Packet Analysis

[Read the full report (PDF)](Approximation_Methods_for_Gaussian_Wave_Packet_Analysis.pdf)

This repository contains a reconstructed LaTeX project for Chenxi Yao's MTH208 report.
The page structure, equations, tables, captions, and seven figures were recovered from
the submitted PDF and checked against a newly compiled 16-page document.

## Files

- `main.tex`: complete LaTeX source.
- `gaussian_wave_packet.png`: Figure 1.
- `lagrange_equidistant.png`: Figure 2.
- `hermite_equidistant.png`: Figure 3.
- `lagrange_chebyshev.png`: Figure 4.
- `hermite_chebyshev.png`: Figure 5.
- `spline_interpolation.png`: Figure 6.
- `least_squares_fitting.png`: Figure 7.
- `Approximation_Methods_for_Gaussian_Wave_Packet_Analysis.pdf`: PDF compiled from `main.tex`.

## Build

Compile with Tectonic:

```text
tectonic main.tex
```

Alternatively, run `pdflatex main.tex` twice with a standard TeX Live or MiKTeX installation.
