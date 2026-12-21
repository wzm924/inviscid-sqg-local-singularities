# Local insertion of finite-time singularities for inviscid surface quasi-geostrophic flow

**Ziming Wang** · Beijing University of Posts and Telecommunications · [ORCID](https://orcid.org/0009-0006-0071-3395)

Zenodo preprint · First posted 21 December 2026 · [Zenodo DOI 10.5281/zenodo.25473357](https://doi.org/10.5281/zenodo.25473357)

[Paper website](https://wzm924.github.io/inviscid-sqg-local-singularities/) · [PDF](main.pdf) · [LaTeX source](main.tex) · [BibTeX](citation.bib) · [Citation](CITATION.cff)

The PDF matches the Zenodo deposit.

## Research question

Can smooth, nonnegative data of compact support produce a finite-time singularity in planar inviscid SQG, and can one shorten a smooth solution’s lifespan while preserving its low frequencies?

## Main results

**[Theorem 1.1, p. 2](https://wzm924.github.io/inviscid-sqg-local-singularities/main.pdf#page=2)**  
Some smooth, compactly supported, nonnegative data on ℝ² develop a finite-time singularity. The data are centrally even and have a unique maximum at the origin, where every derivative of positive order vanishes.

**[Theorem 1.2(ii), p. 3](https://wzm924.github.io/inviscid-sqg-local-singularities/main.pdf#page=3)**  
Every real, centrally even Schwartz function admits compactly supported perturbations that give an arbitrarily short smooth lifespan and have zero moments through any prescribed finite degree.

**[Theorem 1.2(iii), p. 3](https://wzm924.github.io/inviscid-sqg-local-singularities/main.pdf#page=3)**  
One can instead preserve the Fourier transform on any prescribed ball centered at zero. The perturbation can be arbitrarily small in Hˢ for each s < 2.

## 中文导读

**平面上无外力的无黏表面准地转方程（SQG），能否从非负、光滑且紧支撑的初值出发，在有限时间内形成奇性？**

可以。文稿针对 Castro、Córdoba 与 Zheng 讨论的平面问题，构造了满足这些条件的中心偶初值。对任意实值中心偶 Schwartz 背景，还能把光滑解的寿命缩短到任意给定时长以内，同时保持以原点为中心、半径任意指定的频率球内的傅里叶变换不变。

## Subject areas

Inviscid SQG, Finite-time blow-up, Active scalars, Fourier localization, Sobolev spaces. MSC 2020 · 35B44, 35Q35, 35Q86.

## Build the manuscript

The bibliography is included in the source. From the repository root, compile into a separate directory to preserve the distributed PDF.

~~~sh
mkdir build
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
pdflatex -no-shell-escape -interaction=nonstopmode -halt-on-error -output-directory=build main.tex
~~~

To verify the distributed manuscript and source on systems with GNU coreutils, run `sha256sum -c SHA256SUMS.txt`. The original Zenodo deposit is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Other preprints by the author

- [Sharp L^p–L^2 Fourier restriction estimates for smooth surfaces of finite type in R³](https://wzm924.github.io/fourier-restriction-finite-type-surfaces/)
- [Sharp local and global Hausdorff–Young inequalities on Lie groups](https://wzm924.github.io/sharp-hausdorff-young-lie-groups/)
