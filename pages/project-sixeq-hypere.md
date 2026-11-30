---
layout: default
title: "Six-Equation Model with Hyperelastic/Viscoplastic Solids"
description: "Simulation animations and core equations for a six-equation model coupling fluids with hyperelastic and viscoplastic solids."
permalink: /pages/project-sixeq-hypere
---

# Six-equation model with hyperelastic/viscoplastic solids

A research solver for compressible mixtures of fluids and deformable solids, developed at the University of Michigan. These examples show coupled flow and solid response on an Eulerian mesh. **This project page shares simulation results only; the solver source remains private.**

<aside class="card project-role" aria-label="My role">
  <h2>My role</h2>
  <p>I develop and verify C++/AMReX numerical methods for coupled compressible fluid–solid flow, including deformation transport and hyperelastic/viscoplastic response. My work combines solver implementation, verification cases, and analysis of the resulting fluid motion and solid deformation.</p>
</aside>

## Shock-driven bubble collapse near a deformable solid

<p class="simulation-takeaway"><strong>What this shows:</strong> A shock-driven gas bubble collapses in water near a viscoplastic iron wall. The animation connects the fluid pressure and wave field to motion, shear stress, and deformation in the iron.</p>

<figure class="simulation-figure">
<video controlslist="nodownload" class="simulation-video" width="1600" height="900" controls autoplay muted loop playsinline preload="metadata" aria-label="Shock-driven bubble collapse near viscoplastic iron: pressure and numerical schlieren, iron speed and signed shear stress, and wall-surface displacement" poster="{{ '/assets/simulations/solid-bubble-collapse-2026-11-29-poster.png' | relative_url }}">
  <source src="{{ '/assets/simulations/solid-bubble-collapse-2026-11-29.mp4' | relative_url }}" type="video/mp4">
  Your browser does not support embedded video.
</video>
  <figcaption>Iron–water–air simulation. Left: pressure (top) and numerical schlieren (bottom). Centre: speed in the iron-dominated region (top) and signed mixture deviatoric shear stress s<sub>12</sub> (bottom, MPa, symmetric logarithmic colour scale). Right: displacement of the iron volume-fraction 0.5 surface from its initial position, in µm.</figcaption>
</figure>

The clip contains **68 saved states spanning 0–2.799 µs**, with an initial bubble radius of **0.5 mm**. The calculation uses a fixed AMR hierarchy with a finest equivalent resolution of **4096 × 2048** in the refined band. It is a two-dimensional Cartesian half-domain, reflected about y = 0 for display; s<sub>12</sub> changes sign under that reflection. Wall-surface displacement includes overall wall motion and local indentation. Saved states are held in time, with no interpolated physical states.

The pressure waves and collapse-induced loading produce a localized indentation superimposed on the overall wall motion.

  <h2 id="plate-plate-impact">Plate–plate impact</h2>
  <p>An aluminium plate strikes a titanium plate from left to right. The animation follows the evolving material geometry and pressure waves as the plates deform.</p>
  <figure class="simulation-figure">
    <video controlslist="nodownload" class="simulation-video impact-video" width="1000" height="1400" controls autoplay muted loop playsinline preload="metadata" aria-label="Aluminium plate striking a titanium plate from left to right: material geometry and pressure in the solids, from zero to 80.04 microseconds" poster="{{ '/assets/simulations/plate-plate-impact-2026-11-30-poster.jpg' | relative_url }}">
      <source src="{{ '/assets/simulations/plate-plate-impact-2026-11-30.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video.
    </video>
    <figcaption>Aluminium–titanium impact, 0–80.04 µs, using 228 saved states. Left: material geometry. Right: mixture pressure in the solids, in GPa on a logarithmic scale. Solid outlines show current boundaries; dashed outlines show initial boundaries. </figcaption>
  </figure>

  <h2 id="ball-plate-impact">Ball–plate impact</h2>
  <p>A circular iron projectile strikes an aluminium plate. The animation follows projectile flattening, localized plate deformation, and the evolving pressure field.</p>
  <figure class="simulation-figure">
    <video controlslist="nodownload" class="simulation-video impact-video" width="1600" height="1000" controls autoplay muted loop playsinline preload="metadata" aria-label="Iron projectile striking an aluminium plate: material geometry and pressure in the solids, from zero to 38.48 microseconds" poster="{{ '/assets/simulations/ball-plate-impact-2026-11-30-poster.jpg' | relative_url }}">
      <source src="{{ '/assets/simulations/ball-plate-impact-2026-11-30.mp4' | relative_url }}" type="video/mp4">
      Your browser does not support embedded video.
    </video>
    <figcaption>Iron–aluminium impact, 0–38.48 µs, using 48 saved states. The circular projectile represents a disk in this 2D calculation. Left: material geometry. Right: mixture pressure in the solids, in GPa on a logarithmic scale. Solid outlines show current boundaries; dashed outlines show initial boundaries. </figcaption>
  </figure>

## Rotating solid: strong tangential shear

<p class="simulation-takeaway"><strong>What this shows:</strong> The solid responds to a sharp change in rotational speed. The evolving density pattern makes that response visible at two saved times.</p>

<figure class="simulation-figure">
  <a href="{{ '/assets/simulations/hypere-rotating-solid.png' | relative_url }}"><img src="{{ '/assets/simulations/hypere-rotating-solid.png' | relative_url }}" alt="Density snapshots of a rotating aluminium region at 5 and 10 microseconds." width="1991" height="898" loading="lazy"></a>
  <figcaption>Density at 5 and 10 µs for a rotating aluminium region embedded in the same material initially at rest. Radius 0.5 m; angular speed 4000 rad/s, giving a 2000 m/s tangential jump. Archived 800 × 800 calculation with Godunov, Forward Euler, HLLC, and CFL 0.45. This example has no material interface or plasticity.</figcaption>
</figure>

Only two archived states are available for this example, so they are shown as snapshots without inventing intermediate motion.

## Governing equations

The core inviscid transport system couples fluid phases and solid phases. Phase-field terms are omitted. Here k indexes all phases, s indexes solids, and Dₜ = ∂ₜ + u · ∇.

<div class="equation-system" tabindex="0" aria-label="solid transport equations"><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mtable rowspacing="0.25em" columnalign="right left" columnspacing="0em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi>D</mi><mi>t</mi></msub><msub><mi mathvariant="bold">A</mi><mi>s</mi></msub><mo>+</mo><msup><mi mathvariant="bold">L</mi><mi>T</mi></msup><msub><mi mathvariant="bold">A</mi><mi>s</mi></msub></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><msubsup><mi mathvariant="script">K</mi><mi>s</mi><mrow><mi mathvariant="normal">p</mi><mi mathvariant="normal">l</mi></mrow></msubsup><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi>D</mi><mi>t</mi></msub><msub><mi>α</mi><mi>k</mi></msub></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mn>0</mn><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi mathvariant="normal">∂</mi><mi>t</mi></msub><msub><mi>m</mi><mi>k</mi></msub><mo>+</mo><mi mathvariant="normal">∇</mi><mtext> ⁣</mtext><mo>⋅</mo><mo stretchy="false">(</mo><msub><mi>m</mi><mi>k</mi></msub><mi mathvariant="bold">u</mi><mo stretchy="false">)</mo></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mn>0</mn><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi mathvariant="normal">∂</mi><mi>t</mi></msub><msub><mi>H</mi><mi>k</mi></msub><mo>+</mo><mi mathvariant="normal">∇</mi><mtext> ⁣</mtext><mo>⋅</mo><mo stretchy="false">(</mo><msub><mi>H</mi><mi>k</mi></msub><mi mathvariant="bold">u</mi><mo stretchy="false">)</mo></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mo>−</mo><msub><mi>α</mi><mi>k</mi></msub><msub><mi>p</mi><mi>k</mi></msub><mi mathvariant="normal">∇</mi><mtext> ⁣</mtext><mo>⋅</mo><mi mathvariant="bold">u</mi><mo>+</mo><msubsup><mi>Q</mi><mi>k</mi><mrow><mi mathvariant="normal">p</mi><mi mathvariant="normal">l</mi></mrow></msubsup><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi mathvariant="normal">∂</mi><mi>t</mi></msub><mo stretchy="false">(</mo><mi>ρ</mi><mi mathvariant="bold">u</mi><mo stretchy="false">)</mo><mo>+</mo><mi mathvariant="normal">∇</mi><mtext> ⁣</mtext><mo>⋅</mo><mo stretchy="false">(</mo><mi>ρ</mi><mi mathvariant="bold">u</mi><mo>⊗</mo><mi mathvariant="bold">u</mi><mo>−</mo><mi mathvariant="bold-italic">σ</mi><mo stretchy="false">)</mo></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mn>0</mn><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi mathvariant="normal">∂</mi><mi>t</mi></msub><mi mathvariant="script">E</mi><mo>+</mo><mi mathvariant="normal">∇</mi><mtext> ⁣</mtext><mo>⋅</mo><mo stretchy="false">(</mo><mi mathvariant="script">E</mi><mi mathvariant="bold">u</mi><mo>−</mo><mi mathvariant="bold-italic">σ</mi><mi mathvariant="bold">u</mi><mo stretchy="false">)</mo></mrow></mstyle></mtd><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mrow></mrow><mo>=</mo><mn>0.</mn></mrow></mstyle></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{aligned}
 D_t\mathbf A_s+\mathbf L^T\mathbf A_s&amp;=\mathcal K_s^{\mathrm{pl}},\\
 D_t\alpha_k&amp;=0,\\
 \partial_t m_k+\nabla\!\cdot(m_k\mathbf u)&amp;=0,\\
 \partial_t H_k+\nabla\!\cdot(H_k\mathbf u)&amp;=-\alpha_kp_k\nabla\!\cdot\mathbf u+Q_k^{\mathrm{pl}},\\
 \partial_t(\rho\mathbf u)+\nabla\!\cdot(\rho\mathbf u\otimes\mathbf u-\boldsymbol\sigma)&amp;=0,\\
 \partial_t\mathcal E+\nabla\!\cdot(\mathcal E\mathbf u-\boldsymbol\sigma\mathbf u)&amp;=0.
\end{aligned}</annotation></semantics></math></span></div>

<div class="equation-system" tabindex="0" aria-label="solid closure equations"><span class="katex"><math xmlns="http://www.w3.org/1998/Math/MathML" display="block"><semantics><mtable rowspacing="0.25em" columnalign="center" columnspacing="0em"><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><msub><mi mathvariant="bold">A</mi><mi>s</mi></msub><mo>=</mo><msubsup><mi mathvariant="bold">F</mi><mi>s</mi><mrow><mo>−</mo><mi>T</mi></mrow></msubsup><mo separator="true">,</mo><mspace width="1em"/><msub><mi>L</mi><mrow><mi>i</mi><mi>j</mi></mrow></msub><mo>=</mo><msub><mi mathvariant="normal">∂</mi><mi>j</mi></msub><msub><mi>u</mi><mi>i</mi></msub><mo separator="true">,</mo><mspace width="1em"/><mi mathvariant="bold-italic">σ</mi><mo>=</mo><mi mathvariant="bold">S</mi><mo>−</mo><mi>P</mi><mi mathvariant="bold">I</mi><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="bold">S</mi><mo>=</mo><munder><mo>∑</mo><mi>s</mi></munder><msub><mi>m</mi><mi>s</mi></msub><msub><mi mathvariant="bold">T</mi><mi>s</mi></msub><mo separator="true">,</mo><mspace width="2em"/><mi>P</mi><mo>=</mo><munder><mo>∑</mo><mi>k</mi></munder><msub><mi>α</mi><mi>k</mi></msub><msub><mi>p</mi><mi>k</mi></msub><mo separator="true">,</mo></mrow></mstyle></mtd></mtr><mtr><mtd><mstyle scriptlevel="0" displaystyle="true"><mrow><mi mathvariant="script">E</mi><mo>=</mo><munder><mo>∑</mo><mi>k</mi></munder><msub><mi>H</mi><mi>k</mi></msub><mo>+</mo><mstyle scriptlevel="0" displaystyle="false"><mfrac><mn>1</mn><mn>2</mn></mfrac></mstyle><mi>ρ</mi><mi mathvariant="normal">∣</mi><mi mathvariant="bold">u</mi><msup><mi mathvariant="normal">∣</mi><mn>2</mn></msup><mo>+</mo><munder><mo>∑</mo><mi>s</mi></munder><msub><mi>m</mi><mi>s</mi></msub><msub><mi>ε</mi><mi>s</mi></msub><mo stretchy="false">(</mo><msub><mi mathvariant="bold">A</mi><mi>s</mi></msub><mo stretchy="false">)</mo><mi mathvariant="normal">.</mi></mrow></mstyle></mtd></mtr></mtable><annotation encoding="application/x-tex">\begin{gathered}
 \mathbf A_s=\mathbf F_s^{-T},\quad L_{ij}=\partial_j u_i,\quad \boldsymbol\sigma=\mathbf S-P\mathbf I,\\
 \mathbf S=\sum_s m_s\mathbf T_s,\qquad P=\sum_k\alpha_kp_k,\\
 \mathcal E=\sum_kH_k+\tfrac12\rho|\mathbf u|^2+\sum_s m_s\varepsilon_s(\mathbf A_s).
\end{gathered}</annotation></semantics></math></span></div>

Here A is the inverse-transpose deformation gradient, L the velocity gradient, S the mixture deviatoric stress, and σ the total stress. H contains thermal energy; ℰ also includes kinetic and elastic energy. The labelled plastic sources describe deformation and heating. Relaxation processes are applied separately and are not expanded here.

## Related work

- [Six-equation fluid solver: public contribution and droplet-impact results]({{ '/pages/project-compas' | relative_url }})
- [Spherical bubble dynamics: Rayleigh–Plesset and Keller–Miksis]({{ '/pages/bubble-solver' | relative_url }})

<p><a href="{{ '/' | relative_url }}#projects">← Selected work</a></p>

<script defer src="{{ '/assets/js/simulation-media.js' | relative_url }}"></script>
