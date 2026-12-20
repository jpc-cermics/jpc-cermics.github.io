---
layout: home
cover-img: /assets/images/coriolis3.jpg
carousels:
  - images: 
    - image: /assets/images-cermics/image1.jpg
    - image: /assets/images-cermics/image6.jpg
    - image: /assets/images-cermics/image2.jpg
    - image: /assets/images-cermics/image4.jpg
    - image: /assets/images-cermics/image7.jpg
    - image: /assets/images-cermics/image8.jpg
---

{% include cermics-home.html %}

<img src="{{ '/assets/images/jpc.jpg' | relative_url }}"
     alt="Jean-Philippe Chancelier"
     style="float: right; width: 150px; margin: 0 0 20px 20px;" />
<p style="text-align: justify;">
  Researcher at <a href="{{ cermics }}">CERMICS</a> in the
  <a href="{{ cermics }}/optimization">Optimization</a> team and Professor at
  <a href="https://ecoledesponts.fr/">École Nationale des Ponts et Chaussées</a>.
</p>
<div style="clear: both;"></div>

### Books

<a href="http://www.springer.com/fr/book/9783319181370"> 
  <img src="{{ '/assets/images-books/img-bookmso.png' | relative_url }}">
</a>
<a href="http://www.springer.com/math/cse/book/978-1-4419-5526-5">
<img src="{{ '/assets/images-books/img-book-new.png' | relative_url }}">
</a>
<img src="{{ '/assets/images-books/img-book-chinese.png' | relative_url }}">
<a href="http://www.springer.com/west/home/computer/mathematics?SGWID=4-151-22-44240839-0&amp;detailsPage=ppmmedia%7CotherBooks&amp;seqNo=1&amp;CIPageCounter=CI_MORE_BOOKS_BY_AUTHOR1">
  <img src="{{ '/assets/images-books/img-book-init.png' | relative_url }}">
</a>
<a href="http://www.springer.com/east/home/generic/search/results?SGWID=5-40109-22-65671832-0&amp;SHORTCUT=www.springer.com/sgw/cda/frontpage/0,11855,5-40109-22-65671832-0,00.html">
  <img src="{{ '/assets/images-books/img-book-scicos.png' | relative_url }}">
</a>
<a href="http://www.lavoisier.fr/notice/gbJLO6OOKNXLSRSO.html">
  <img src="{{ '/assets/images-books/img-book-birk.png' | relative_url }}">
</a>

### Publications

See the list of [publications]({{ '/publications' | relative_url }}).

### Research Themes

<style>
  .themes {position: relative; margin: 1em 0 2em; padding-left: 1.4em; border-left: 3px solid #d0d7de;}
  .theme {position: relative; background: #f8f9fb; border: 1px solid #e3e6ea; border-radius: 8px; padding: .8em 1.1em; margin: 0 0 1em; text-align: justify;}
  .theme::before {content: ""; position: absolute; left: calc(-1.4em - 8px); top: 1.1em; width: 11px; height: 11px; border-radius: 50%; background: #2a6fdb; border: 2px solid #fff;}
  .theme .period {display: inline-block; background: #2a6fdb; color: #fff; font-size: .8em; font-weight: 600; padding: 2px 10px; border-radius: 999px; margin-bottom: .5em;}
  .theme p {margin: 0 0 .5em;}
  .theme ul {margin: .3em 0 .5em;}
  .theme details {margin-top: .4em; border-top: 1px dashed #ccd; padding-top: .4em;}
  .theme summary {cursor: pointer; color: #2a6fdb; font-size: .9em;}
  .theme details p {font-size: .92em; color: #444;}
</style>

<div class="themes" markdown="1">

<div class="theme" markdown="1">
<span class="period">2024 onwards</span>

Formal proofs, a new direction. Coq-checked proofs of
conditional separation and of the Sands–Sauer–Woodrow theorem.

</div>

<div class="theme" markdown="1">
<span class="period">2020 onwards</span>

Information structures, games and causality with M. De Lara and
B. Heymann. This includes Kuhn's equivalence theorem (Games and Economic
Behavior 2022), conditional separation and causal inference.

</div>

<div class="theme" markdown="1">
<span class="period">2019 onwards</span>

Tropical (min-plus) dynamic programming with M. Akian and
B. Tran (CDC 2019, MTNS 2022, Annals of OR 2025).

</div>

<div class="theme" markdown="1">
<span class="period">2019 onwards</span>

Generalized convexity and sparsity with Michel De Lara, Seta
Rakotomandimby, Adrien Le Franc, Antoine Deza and Lionel Pournin. Capra
conjugacies and the ℓ<sub>0</sub> pseudonorm with M. De Lara, five of them in
the Journal of Convex Analysis. This work extends
to the geometry of norms (submitted to JMLR) and to machine learning
(Fitzpatrick losses, NeurIPS 2024).

<details>
<summary>More on Capra conjugacies and the ℓ<sub>0</sub> pseudonorm</summary>
<p style="text-align: justify;">
The ℓ<sub>0</sub> pseudonorm counts the nonzero entries of a vector and is
central to exact sparse optimization. As its Fenchel biconjugate is zero,
classical convex analysis fails. Instead, we develop a generalized convexity
based on Capra (Constant Along Primal RAys) couplings, built from a source
norm. We introduce orthant-strictly monotonic norms (e.g. ℓ<sub>p</sub>,
1 &lt; p &lt; ∞) together with generalized top-k and k-support norms. With
these, we prove that ℓ<sub>0</sub> is Capra-convex, that is, equal to its
Capra-biconjugate, when the source norm and its dual are orthant-strictly
monotonic. Surprisingly, ℓ<sub>0</sub> then coincides, on the unit sphere of
the source norm, with a proper convex lower semicontinuous function ("hidden
convexity"). Capra conjugates and subdifferentials yield variational
formulations and new norm-ratio lower bounds for ℓ<sub>0</sub>. We also cover
a unified theory of polarity for functions, the geometry of k-support dual
norms promoting k-sparse solutions, the characterization of Capra-convex
sets, and a convergent Capra-cutting plane method for ℓ<sub>0</sub>
minimization. Finally, H0-couplings extend the approach to all 0-homogeneous
functions and yield their best convex lower envelopes, in particular for
ℓ<sub>0</sub>.
</p>
</details>

</div>

<div class="theme" markdown="1">
<span class="period">2018 onwards</span>

Multistage stochastic optimization and decomposition with
Pierre Carpentier, Guy Cohen, Michel De Lara and PhD students.

- Methods: SDDP bounds, decomposition (spatial, temporal, time blocks,
  two time scales) and time consistency.
- Applications: hydro valleys, microgrids, a subway station, energy
  storage, hydrogen, maintenance, reservoirs, intraday markets and
  low-thrust space trajectories.

<details>
<summary>More on multistage stochastic optimization and decomposition</summary>
<p style="text-align: justify;">
A first theme is the framing of such problems: information structures,
non-anticipativity, risk. A second theme is decomposition–coordination:
splitting large problems along time, scenarios or space. We combine these
decompositions, for instance spatial coordination with dynamic programming.
Time-block decomposition lets us handle two-time-scale problems with hundreds
of thousands of stages. Price and resource coordination give upper and lower
bounds on the optimal cost, and policies usable online. We also study time
consistency, chance constraints, and the differentiability of value
functions. Our energy applications include unit commitment, hydro valleys,
multi-usage dams and urban microgrids. They also include battery aging and
renewal, braking-energy storage in subways, and home solar with storage. We
assess our methods by simulation against model predictive control.
</p>
</details>

</div>

<div class="theme" markdown="1">
<span class="period">Ongoing</span>

Scientific software, Nsp and ScicosLab, with François Delebecque,
Ramine Nikoukhah, Bruno Pinçon and others. Nsp is a GPL scientific computing
environment, a complete rewrite of ScilabGtk; ScicosLab is its Scilab 4 based
predecessor and the reference software of the book *Modeling and Simulation
in Scilab/Scicos with ScicosLab 4.4* (Springer, 2010). See the
[Nsp]({{ '/nsp' | relative_url }}) page for details. Related work: a
Premia/Nsp parallel benchmark (2010), Scicos code generation (2015) and
Simulink→Modelica translation (Modelica Conference 2019).

</div>

<div class="theme" markdown="1">
<span class="period">2002–2013</span>

Stochastic control, finance and fixed points.

- Impulse control and optimal stopping (with Øksendal and Sulem), and
  risk-sensitive portfolio optimization.
- Single-author papers on iterative schemes for nonexpansive mappings
  (JMAA, Nonlinear Analysis).
- Foundations of stochastic optimization: measurability constraints
  (SIAM J. Optim. 2009) and dynamic consistency.
- Risk-averse bandit problems (Transportation Science).

</div>

<div class="theme" markdown="1">
<span class="period">1994–1998</span>

PDE models in water engineering.
Settling-tank models, mostly with M. (Cohen) De Lara and F. Pacard,
published in SIAM J. Appl. Math., M3AS, CRAS and Water Research
(3 papers). Also tracing river pollution sources and hydro scheduling
by decomposition.

</div>

<div class="theme" markdown="1">
<span class="period">1986–1990</span>

Computer algebra for control.
The Pandore expert system, with Jean-Pierre Quadrat, Agnès Sulem and
Claude Gomez. It generated Fortran and LaTeX code automatically (Macrofort,
Macrotex) and wrote reports on stochastic control problems.

</div>

</div>

### Software

<style>
  .software {display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 1em; margin: 1em 0 2em;}
  .software .sw {background: #f8f9fb; border: 1px solid #e3e6ea; border-top: 4px solid #2a6fdb; border-radius: 8px; padding: .8em 1.1em; text-align: justify;}
  .software .sw h4 {margin: 0 0 .4em; font-size: 1.1em;}
  .software .sw p {margin: 0 0 .6em; font-size: .93em;}
  .software .sw .links {font-size: .88em; text-align: left;}
  .software .sw .links a {display: inline-block; margin: 0 .5em .2em 0; padding: 1px 10px; border: 1px solid #2a6fdb; border-radius: 999px; text-decoration: none;}
</style>

<div class="software">

<div class="sw">
<h4>Nsp</h4>
<p>A GPL Matlab/Scilab-like scientific software written in C, with GTK bindings,
Cairo/OpenGL graphics and its own version of Scicos. Developed with B. Pinçon,
R. Nikoukhah, F. Delebecque and others.</p>
<div class="links">
<a href="{{ '/nsp' | relative_url }}">Page</a>
<a href="https://github.com/jpc-cermics/nsp2">GitHub</a>
</div>
</div>

<div class="sw">
<h4>ScicosLab</h4>
<p>Formerly ScilabGtk, based on Scilab 4. It distributes Scicos, a block-diagram
modeler and simulator for hybrid systems, and is the reference software of the
book <em>Modeling and Simulation in Scilab/Scicos with ScicosLab 4.4</em>.</p>
<div class="links">
<a href="{{ '/scicoslab' | relative_url }}">Page</a>
<a href="https://github.com/jpc-cermics/scicoslab">GitHub</a>
<a href="http://www.scicos.org/book.html">Book</a>
</div>
</div>

<div class="sw">
<h4>Scicos</h4>
<p>Scicos 4.4, the block-diagram modeler and simulator for hybrid systems,
as a standalone project.</p>
<div class="links">
<a href="https://nsp-project.github.io/scicos">Page</a>
<a href="https://github.com/jpc-cermics/scicos-4.4">GitHub</a>
</div>
</div>

<div class="sw">
<h4>Coq / Rocq proofs</h4>
<p>Formal proofs: conditional separation as a binary relation (Coq) and the
Sands–Sauer–Woodrow theorem (Rocq/mathcomp).</p>
<div class="links">
<a href="https://github.com/jpc-cermics/relations">GitHub</a>
<a href="https://hal.archives-ouvertes.fr/hal-03315809v3">Conditional separation (HAL)</a>
</div>
</div>

</div>
